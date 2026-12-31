
Manual de Producción: Ansible + Semaphore UI en Docker
==========================================================

:Versión: 1.1 (producción corregida)
:Fecha: 2026-12-31
:Entorno: Rocky Linux 9
:Propósito: Guía paso a paso para montar un servidor Ansible con GUI en producción,
           usando usuario de servicio y claves SSH en archivos montados

.. contents:: Contenido
   :depth: 3

----------------------------------------------------------
1. Arquitectura y decisiones de diseño
----------------------------------------------------------

**Conclusión clave**: En producción no se usa ``root``. Se crea un usuario de
servicio dedicado ``ansible`` en cada nodo gestionado, se prohíbe el inicio de
sesión por contraseña, y Ansible eleva privilegios mediante ``become`` (sudo).
Las claves SSH se leen desde archivos JSON montados en el contenedor, no desde
la base de datos de Semaphore.

**Arquitectura implementada**:

+-----------------------------------+-----------------------------------+
| Rol                               | Componente                        |
+===================================+===================================+
| Nodo controlador (Ansible + GUI)  | Docker + Semaphore UI             |
+-----------------------------------+-----------------------------------+
| Nodo gestionado (host de prueba)  | Rocky Linux + usuario ``ansible`` |
+-----------------------------------+-----------------------------------+

**Por qué Docker + Semaphore y no Kubernetes + AWX**:

- Semaphore es un binario único, compatible con Docker/binario/Helm.
- AWX oficialmente solo recomienda Kubernetes; su solución Docker está marcada
  como "solo desarrollo/pruebas".
- Para un equipo pequeño/mediano, Semaphore cubre el 90% de las necesidades
  con una fracción del costo de mantenimiento.

----------------------------------------------------------
2. Prerrequisitos
----------------------------------------------------------

- Rocky Linux 9 (nodo controlador) con acceso a Internet
- Al menos 2 CPU / 4 GB RAM
- Docker Engine 24+ y Docker Compose V2
- Un nodo gestionado (otra máquina Rocky Linux o VM) accesible por SSH
- Puerto 3000 abierto en firewall (o detrás de Nginx con HTTPS)

----------------------------------------------------------
3. Instalación de Docker en el nodo controlador
----------------------------------------------------------

.. code-block:: bash

   sudo dnf install -y dnf-plugins-core
   sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
   sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
   sudo systemctl enable --now docker
   docker version
   docker compose version

----------------------------------------------------------
4. Preparación del nodo gestionado (usuario de servicio)
----------------------------------------------------------

4.1 Crear usuario de servicio ansible
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

En el nodo gestionado (por ejemplo ``192.168.123.42``), usando temporalmente
root o un usuario administrador:

.. code-block:: bash

   sudo useradd ansible \
     --system --create-home \
     --comment "Ansible Automation Platform service account"
   id ansible

4.2 Configurar sudo sin contraseña
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   sudo tee /etc/sudoers.d/ansible <<'EOF'
   # Reglas para la cuenta de servicio ansible
   ansible ALL=(ALL) NOPASSWD: ALL
   EOF
   sudo chmod 0440 /etc/sudoers.d/ansible
   sudo visudo -cf /etc/sudoers.d/ansible

4.3 Asegurar Python y sshd
~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   sudo dnf install -y python3 openssh-server
   sudo systemctl enable --now sshd

4.4 Distribuir la clave pública al usuario ansible
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

En el nodo controlador:

.. code-block:: bash

   ssh-copy-id -i ~/.ssh/id_ed25519.pub ansible@192.168.123.42

4.5 Prohibir autenticación por contraseña para ansible
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

En el nodo gestionado:

.. code-block:: bash

   sudo tee /etc/ssh/sshd_config.d/60-ansible.conf <<'EOF'
   Match User ansible
       PasswordAuthentication no
   EOF
   sudo sshd -t
   sudo systemctl restart sshd

4.6 Verificar conexión y sudo
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

En el nodo controlador:

.. code-block:: bash

   ssh -i ~/.ssh/id_ed25519 ansible@192.168.123.42 "hostname"
   ssh -i ~/.ssh/id_ed25519 ansible@192.168.123.42 "sudo -n whoami"

El segundo comando debe devolver ``root``.

----------------------------------------------------------
5. Despliegue de Semaphore UI
----------------------------------------------------------

5.1 Crear directorios de trabajo
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   sudo mkdir -p /opt/semaphore/{data,playbooks,secrets}
   sudo chown -R $USER:$USER /opt/semaphore
   cd /opt/semaphore

5.2 Generar archivo JSON de la clave SSH (modo File)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

El formato que espera Semaphore es JSON, con ``login``, ``passphrase`` y
``private_key``:

.. code-block:: bash

   jq -n --arg login ansible --rawfile key ~/.ssh/id_ed25519 \
   '{login: $login, passphrase: "", private_key: $key}' \
   > /opt/semaphore/secrets/ansible_ssh.json

5.2.1 Verificar el formato del archivo JSON
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

El archivo debe ser un objeto JSON válido con tres campos: ``login``,
``passphrase`` y ``private_key``. Para verificarlo:

.. code-block:: bash

   cat /opt/semaphore/secrets/ansible_ssh.json | jq .

La salida debe mostrar el JSON formateado, con ``private_key`` conteniendo
la clave completa (incluyendo ``-----BEGIN`` y ``-----END``). Si ``jq``
informa un error de parseo, el archivo está mal formado y Semaphore fallará
con ``secret must be valid json``.

5.2.2 Verificar que el usuario del contenedor puede leer el archivo
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

El contenedor de Semaphore se ejecuta como UID 1001. El archivo debe ser
legible por ese UID:

.. code-block:: bash

   sudo chown 1001:1001 /opt/semaphore/secrets/ansible_ssh.json
   sudo chmod 0400 /opt/semaphore/secrets/ansible_ssh.json

5.2.3 Corregir permisos del directorio de datos
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   sudo chown -R 1001:1001 /opt/semaphore/data
   sudo chmod -R 755 /opt/semaphore/data

5.2.4 Verificar que el archivo está montado dentro del contenedor
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   docker exec semaphore ls -l /var/lib/semaphore/secrets/ansible_ssh.json
   docker exec semaphore cat /var/lib/semaphore/secrets/ansible_ssh.json | head -c 200

La primera debe mostrar el archivo con permisos ``-r--------`` y propietario
UID 1001. La segunda debe mostrar el inicio del JSON.

5.3 Crear ``docker-compose.yml``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: yaml

   services:
     semaphore:
       image: semaphoreui/semaphore-community:v2.20.24
       container_name: semaphore
       restart: unless-stopped
       ports:
         - "3000:3000"
       volumes:
         - ./data:/var/lib/semaphore
         - ./playbooks:/playbooks
         - ./secrets:/var/lib/semaphore/secrets
       environment:
         SEMAPHORE_DB_DIALECT: sqlite
         SEMAPHORE_DB_PATH: /var/lib/semaphore
         SEMAPHORE_SECRETS_PATH: /var/lib/semaphore/secrets
         SEMAPHORE_ADMIN: admin
         SEMAPHORE_ADMIN_PASSWORD: r00tme
         SEMAPHORE_ADMIN_NAME: "Admin"
         SEMAPHORE_ADMIN_EMAIL: admin@localhost
         SEMAPHORE_WEB_ROOT: "http://192.168.123.100:3000"

.. note::

   **Hallazgo clave**: la imagen ``semaphoreui/semaphore:v2.21.0`` no existe
   en Docker Hub. Se debe usar ``semaphoreui/semaphore-community:v2.20.24``.

.. warning::

   **Hallazgo clave**: si no se especifica ``SEMAPHORE_DB_PATH`` correctamente
   y no se corrigen los permisos del directorio ``data``, el contenedor entra
   en bucle de reinicio con ``panic: unable to open database file (14)``.
   Asegúrate de que la variable esté escrita exactamente como
   ``SEMAPHORE_DB_PATH`` (no ``EMAPHORE_DB_PATH``).

.. note::

   El bloque ``ANSIBLE_SSH_KEY`` que se usó durante las pruebas del modo Env
   ya no es necesario cuando se usa el modo File. Se puede eliminar de
   ``docker-compose.yml`` para mantener la configuración limpia.

5.4 Iniciar el servicio
~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   docker compose up -d
   docker compose logs -f semaphore

Esperar hasta ver ``Server is running`` y ``You are all setup Admin!``.

5.5 Verificar acceso
~~~~~~~~~~~~~~~~~~~~

Abrir ``http://192.168.123.100:3000`` en el navegador e iniciar sesión con
``admin`` / ``r00tme``.

----------------------------------------------------------
6. Configuración de Semaphore UI (interfaz web)
----------------------------------------------------------

El orden de configuración **no puede invertirse**. La plantilla de tarea
necesita referenciar el repositorio y el inventario, y ambos necesitan
credenciales del Key Store.

6.1 Crear Proyecto
~~~~~~~~~~~~~~~~~~

1. En la barra lateral, seleccionar **New Project**.
2. Nombre: ``ansible-prod``.
3. **No marcar Demo**.
4. Clic en **Create**.

6.2 Configurar Key Store (modo File)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. warning::

   **Hallazgo clave**: en la versión Community ``v2.20.24``, la pestaña
   ``Env`` muestra erróneamente un mensaje de "solo disponible para PRO".
   La pestaña ``File`` es la que funciona en Community. Usar siempre ``File``.

1. **Key Store** → **New Key**.
2. **Key Name**: ``ssh-ansible-file``.
3. Seleccionar la pestaña **FILE** (no ``ENV``).
4. **Path**: ``/var/lib/semaphore/secrets/ansible_ssh.json``.
5. **Type**: ``SSH Key``.
6. Clic en **CREATE**.

.. note::

   La etiqueta del cuadro de entrada de la pestaña ``File`` puede mostrar
   erróneamente "Environment variable name". Completar igualmente la ruta
   absoluta del archivo JSON dentro del contenedor.

6.3 Configurar Repositorio
~~~~~~~~~~~~~~~~~~~~~~~~~~

**Opción A: ruta local (laboratorio)**

Primero crear el Playbook en el host:

.. code-block:: bash

   cat > /opt/semaphore/playbooks/ping-test.yml <<'EOF'
   ---
   - name: Prueba de conectividad Ansible
     hosts: all
     gather_facts: no
     tasks:
       - name: Ping a los hosts gestionados
         ansible.builtin.ping:
   EOF

Luego en Semaphore:

1. **Repositories** → **New Repository**.
2. **Name**: ``local-playbooks``.
3. **URL or path**: ``/playbooks``.
4. **Branch**: vacío.
5. **Access Key**: ``None``.
6. Crear.

**Opción B: repositorio Git remoto**

1. **URL**: ``https://github.com/tu-usuario/tu-repo.git``.
2. **Branch**: ``main``.
3. **Access Key**: la clave del Key Store (si es privado).
4. Crear.

6.4 Configurar Inventario
~~~~~~~~~~~~~~~~~~~~~~~~~

1. **Inventory** → **New Inventory**.
2. **Name**: ``prod-hosts``.
3. **User Credentials**: seleccionar ``ssh-ansible-file``.
4. **Type**: ``static``.
5. Contenido:

.. code-block:: ini

   [targets]
   target01 ansible_host=192.168.123.42 ansible_user=ansible

6. Crear.

.. warning::

   **Hallazgo clave**: si el inventario tiene ``ansible_user=root`` o
   ``ansible_user=deploy``, la autenticación fallará. Debe coincidir con el
   usuario de servicio ``ansible``.

6.5 Crear Plantilla de tarea
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. **Task Templates** → **New Template** → **Ansible Playbook**.
2. Configurar:

+----------------------+-----------------------------------+
| Campo                | Valor                             |
+======================+===================================+
| **Name**             | ``ping-test``                     |
+----------------------+-----------------------------------+
| **Repository**       | ``local-playbooks``               |
+----------------------+-----------------------------------+
| **Playbook**         | ``ping-test.yml``                 |
+----------------------+-----------------------------------+
| **Inventory**        | ``prod-hosts``                    |
+----------------------+-----------------------------------+

3. Marcar **Skip Galaxy install** (si no hay dependencias de Galaxy).
4. Crear.

6.6 Ejecutar y verificar
~~~~~~~~~~~~~~~~~~~~~~~~

1. En la lista de plantillas, clic en **Run** junto a ``ping-test``.
2. Dejar **Dry Run** y **Diff** desmarcados.
3. Clic en **Run**.
4. Revisar el log hasta ver:

.. code-block:: text

   PLAY RECAP *********************************************************************
   target01                   : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

``unreachable=0`` y ``failed=0`` confirman que todo el enlace funciona.

----------------------------------------------------------
7. Playbook con privilegios (become)
----------------------------------------------------------

Para tareas que requieren root, no se inicia sesión como root; se eleva con
``become: yes``:

.. code-block:: yaml

   ---
   - name: Instalar y configurar chrony
     hosts: targets
     become: yes
     tasks:
       - name: Asegurar que chrony está instalado
         ansible.builtin.dnf:
           name: chrony
           state: present

       - name: Asegurar que chronyd está en ejecución
         ansible.builtin.service:
           name: chronyd
           state: started
           enabled: yes

Ejecutar en Semaphore y observar ``changed=1`` o ``changed=2``.

----------------------------------------------------------
8. Resumen del orden de configuración
----------------------------------------------------------

+------+-----------------------------------+-----------------------------+
| Paso | Qué configurar                    | Depende de                  |
+======+===================================+=============================+
| 1    | Proyecto                          | ninguno                     |
+------+-----------------------------------+-----------------------------+
| 2    | Key Store (modo File)             | archivo JSON montado        |
+------+-----------------------------------+-----------------------------+
| 3    | Repositorio                       | Key Store (si Git privado)  |
+------+-----------------------------------+-----------------------------+
| 4    | Inventario                        | Key Store                   |
+------+-----------------------------------+-----------------------------+
| 5    | Plantilla de tarea                | Repositorio + Inventario    |
+------+-----------------------------------+-----------------------------+
| 6    | Ejecutar tarea                    | Plantilla de tarea          |
+------+-----------------------------------+-----------------------------+

----------------------------------------------------------
9. Problemas encontrados y soluciones
----------------------------------------------------------

+----------------------------------------------------+----------------------------------------------------+
| Síntoma                                            | Solución                                           |
+====================================================+====================================================+
| ``image not found`` para ``v2.21.0``               | Usar ``semaphore-community:v2.20.24``              |
+----------------------------------------------------+----------------------------------------------------+
| Bucle de reinicio ``unable to open database file`` | Añadir ``SEMAPHORE_DB_PATH`` + ``chown 1001:1001`` |
+----------------------------------------------------+----------------------------------------------------+
| ``Permission denied (publickey)``                  | Corregir ``ansible_user`` en inventario a ``ansible`` |
+----------------------------------------------------+----------------------------------------------------+
| Pestaña ``Env`` muestra mensaje PRO                | Usar pestaña ``File`` en Community                 |
+----------------------------------------------------+----------------------------------------------------+
| ``secret must be valid json``                      | El archivo JSON debe contener login/passphrase/private_key |
+----------------------------------------------------+----------------------------------------------------+
| WARNING Python interpreter discovery               | Opcional: fijar ``ansible_python_interpreter``     |
+----------------------------------------------------+----------------------------------------------------+
| WARNING post-quantum key exchange                  | Ignorar (notificación de seguridad, no error)      |
+----------------------------------------------------+----------------------------------------------------+

----------------------------------------------------------
10. Próximos pasos (hacia producción completa)
----------------------------------------------------------

1. **Agregar más hosts** al inventario y ejecutar en lote.
2. **Playbooks con tareas reales**: instalar software, configurar servicios.
3. **Conectar Playbooks a Git**: control de versiones y colaboración.
4. **Ansible Vault**: cifrado de secretos en variables.
5. **HTTPS**: Nginx + certificado SSL delante de Semaphore.
6. **Respaldos**: programar backup de la base de datos SQLite.
7. **Migrar a PostgreSQL**: si se necesita alta disponibilidad.
8. **AWX en Kubernetes**: cuando se requiera RBAC y flujos de trabajo complejos.

----------------------------------------------------------
11. Lista de verificación de producción
----------------------------------------------------------

+----------------------------------------------------+-----------+-----------------------------------+
| Elemento                                           | Estado    | Explicación                       |
+====================================================+===========+===================================+
| Usuario de servicio ``ansible`` creado             | Obligatorio | Sin usar root                   |
+----------------------------------------------------+-----------+-----------------------------------+
| Sudo sin contraseña para ``ansible``               | Obligatorio | Para ``become: yes``            |
+----------------------------------------------------+-----------+-----------------------------------+
| Contraseña SSH prohibida para ``ansible``          | Obligatorio | Solo clave pública              |
+----------------------------------------------------+-----------+-----------------------------------+
| Clave SSH en archivo JSON (modo File)              | Obligatorio | No en base de datos             |
+----------------------------------------------------+-----------+-----------------------------------+
| ``SEMAPHORE_DB_PATH`` correctamente escrita        | Obligatorio | Evitar bucle de reinicio        |
+----------------------------------------------------+-----------+-----------------------------------+
| ``ansible-vault`` para secretos                    | Obligatorio | No texto plano en Git           |
+----------------------------------------------------+-----------+-----------------------------------+
| HTTPS en Semaphore                                 | Obligatorio | Nginx reverse proxy + TLS       |
+----------------------------------------------------+-----------+-----------------------------------+
| Respaldo de base de datos                          | Obligatorio | Programar backups               |
+----------------------------------------------------+-----------+-----------------------------------+
| Playbooks en Git                                   | Obligatorio | Control de versiones            |
+----------------------------------------------------+-----------+-----------------------------------+
| Separar inventarios prod/test                      | Recomendado | Evitar cambios accidentales     |
+----------------------------------------------------+-----------+-----------------------------------+
