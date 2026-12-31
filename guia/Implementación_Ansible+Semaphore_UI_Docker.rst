Manual de Implementación: Ansible + Semaphore UI en Docker
==========================================================

:Versión: 1.0
:Fecha: 2026-12-31
:Entorno: Rocky Linux 9
:Propósito: Guía paso a paso para montar un servidor Ansible con GUI en producción

.. contents:: Contenido
   :depth: 3

----------------------------------------------------------
1. Arquitectura y decisiones de diseño
----------------------------------------------------------

**Conclusión clave**: Ansible Core no tiene GUI. Para producción ligera se recomienda
**Semaphore UI en Docker**; para equipos grandes con RBAC y flujos de trabajo complejos,
AWX en Kubernetes.

**Arquitectura implementada**:

+-----------------------------------+-----------------------------------+
| Rol                               | Componente                        |
+===================================+===================================+
| Nodo controlador (Ansible + GUI)  | Docker + Semaphore UI             |
+-----------------------------------+-----------------------------------+
| Nodo gestionado (host de prueba)  | Rocky Linux con SSH + Python 3.9  |
+-----------------------------------+-----------------------------------+

**Por qué Docker + Semaphore y no Kubernetes + AWX**:

- Semaphore es un binario único, compatible con Docker/binario/Helm, carga operativa baja.
- AWX oficialmente solo recomienda Kubernetes; su solución Docker está marcada como
  "solo desarrollo/pruebas".
- Para un equipo pequeño/mediano, Semaphore cubre el 90% de las necesidades con
  una fracción del costo de mantenimiento.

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
4. Despliegue de Semaphore UI
----------------------------------------------------------

4.1 Crear directorio de trabajo
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   sudo mkdir -p /opt/semaphore/{data,playbooks}
   sudo chown -R $USER:$USER /opt/semaphore
   cd /opt/semaphore

4.2 Crear ``docker-compose.yml``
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
       environment:
         SEMAPHORE_DB_DIALECT: sqlite
         SEMAPHORE_DB_PATH: /var/lib/semaphore
         SEMAPHORE_ADMIN: admin
         SEMAPHORE_ADMIN_PASSWORD: CambiaEstaClave123!
         SEMAPHORE_ADMIN_NAME: "Admin"
         SEMAPHORE_ADMIN_EMAIL: admin@localhost
         SEMAPHORE_WEB_ROOT: "http://TU_IP:3000"

.. note::

   **Hallazgo clave**: la imagen ``semaphoreui/semaphore:v2.21.0`` no existe
   en Docker Hub (error "not found"). Se debe usar el repositorio
   ``semaphoreui/semaphore-community`` con una etiqueta disponible como
   ``v2.20.24``.

4.3 Corregir permisos del directorio de datos
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

El contenedor de Semaphore se ejecuta como UID 1001. Es necesario que
``./data`` sea escribible por ese UID:

.. code-block:: bash

   sudo chown -R 1001:1001 /opt/semaphore/data
   sudo chmod -R 755 /opt/semaphore/data

.. warning::

   **Hallazgo clave**: si no se especifica ``SEMAPHORE_DB_PATH`` y no se
   corrigen los permisos, el contenedor entra en bucle de reinicio con
   ``panic: unable to open database file (14)``.

4.4 Iniciar el servicio
~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   docker compose up -d
   docker compose logs -f semaphore

Esperar hasta ver ``Server is running`` y ``You are all setup Admin!``.

4.5 Verificar acceso
~~~~~~~~~~~~~~~~~~~~

Abrir ``http://TU_IP:3000`` en el navegador e iniciar sesión con
``admin`` o ``admin@localhost``.

----------------------------------------------------------
5. Preparación del nodo gestionado
----------------------------------------------------------

En la máquina de prueba (por ejemplo ``192.168.123.42``):

.. code-block:: bash

   sudo systemctl enable --now sshd
   sudo dnf install -y python3
   echo 'root ALL=(ALL) NOPASSWD: ALL' | sudo tee /etc/sudoers.d/root-nopasswd
   sudo chmod 440 /etc/sudoers.d/root-nopasswd

----------------------------------------------------------
6. Generación y distribución de claves SSH
----------------------------------------------------------

6.1 Generar el par de claves en el nodo controlador
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519

Se generan dos archivos:

+-----------------------------+-----------------------------------+
| Archivo                     | Uso                               |
+=============================+===================================+
| ``~/.ssh/id_ed25519``       | Clave privada → pegar en Semaphore|
+-----------------------------+-----------------------------------+
| ``~/.ssh/id_ed25519.pub``   | Clave pública → copiar al host    |
+-----------------------------+-----------------------------------+

6.2 Copiar la clave pública al nodo gestionado
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   ssh-copy-id -i ~/.ssh/id_ed25519.pub root@192.168.123.42

6.3 Verificar conexión sin contraseña
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   ssh -i ~/.ssh/id_ed25519 root@192.168.123.42 "hostname"

Debe devolver el nombre del host sin pedir contraseña.

.. warning::

   **Hallazgo clave**: la advertencia sobre "post-quantum key exchange"
   de OpenSSH 10.1+ es solo una notificación de seguridad, no un error.
   Puede ignorarse.

----------------------------------------------------------
7. Configuración de Semaphore UI (interfaz web)
----------------------------------------------------------

El orden de configuración **no puede invertirse**. La plantilla de tarea
necesita referenciar el repositorio y el inventario, y ambos necesitan
credenciales del Key Store.

7.1 Crear Proyecto
~~~~~~~~~~~~~~~~~~

1. En la barra lateral, seleccionar **New Project**.
2. Nombre: ``ansible-lab``.
3. **No marcar Demo**.
4. Clic en **Create**.

7.2 Configurar Key Store (credenciales SSH)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. **Key Store** → **New Key**.
2. **Type**: ``SSH Key``.
3. **Name**: ``ssh-root-key``.
4. **Login**: ``root``.
5. **Private Key**: pegar el contenido completo de ``~/.ssh/id_ed25519``
   (desde ``-----BEGIN`` hasta ``-----END``).
6. **Passphrase**: dejar vacío.
7. Guardar.

7.3 Configurar Repositorio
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

7.4 Configurar Inventario
~~~~~~~~~~~~~~~~~~~~~~~~~

1. **Inventory** → **New Inventory**.
2. **Name**: ``lab-hosts``.
3. **User Credentials**: seleccionar ``ssh-root-key``.
4. **Type**: ``static``.
5. Contenido:

.. code-block:: ini

   [targets]
   target01 ansible_host=192.168.123.42 ansible_user=root

6. Crear.

.. warning::

   **Hallazgo clave**: el error ``Permission denied (publickey)``
   inicialmente se debió a que el inventario tenía ``ansible_user=deploy``.
   Al cambiarlo a ``ansible_user=root``, la conexión funcionó.

7.5 Crear Plantilla de tarea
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
| **Inventory**        | ``lab-hosts``                     |
+----------------------+-----------------------------------+

3. Marcar **Skip Galaxy install** (si no hay dependencias de Galaxy).
4. Crear.

7.6 Ejecutar y verificar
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
8. Resumen del orden de configuración
----------------------------------------------------------

+------+-----------------------------------+-----------------------------+
| Paso | Qué configurar                    | Depende de                  |
+======+===================================+=============================+
| 1    | Proyecto                          | ninguno                     |
+------+-----------------------------------+-----------------------------+
| 2    | Key Store (clave SSH)             | ninguno                     |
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
| ``Permission denied (publickey)``                  | Corregir ``ansible_user`` en inventario a ``root`` |
+----------------------------------------------------+----------------------------------------------------+
| WARNING Python interpreter discovery               | Opcional: fijar ``ansible_python_interpreter``     |
+----------------------------------------------------+----------------------------------------------------+
| WARNING post-quantum key exchange                  | Ignorar (notificación de seguridad, no error)      |
+----------------------------------------------------+----------------------------------------------------+

----------------------------------------------------------
10. Próximos pasos (hacia producción)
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
| Autenticación SSH por clave                        | Obligatorio | Desactivar contraseñas          |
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
