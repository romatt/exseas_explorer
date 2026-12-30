========================
Extreme Seasons Explorer
========================

INTEXseas Extreme Seasons Explorer

* Free software: MIT license

Setup for production
--------------------

The production service runs the Dash application with Gunicorn on
``127.0.0.1:8002``. Apache proxies requests to it. The paths below match
``deploy.sh`` and the files under ``service/``.

1. Install Git, Python 3.12 and Poetry on the host. Create the service
   account once, then clone into a dedicated deployment checkout::

       useradd --system --no-create-home --shell /sbin/nologin exseas_explorer
       mkdir -p /opt/exseas_explorer
       cd /opt/exseas_explorer
       git clone https://github.com/romatt/exseas_explorer.git
       cd exseas_explorer

2. Place the raw data in ``exseas_explorer/data/`` inside the checkout.
   The service account needs read access to the application, virtual
   environment and data. Do not create a project-local ``.venv``. The
   launcher expects the virtual environment at ``/opt/exseas_explorer/venv``.

3. Register the supplied systemd unit before the first deployment::

       ln -s /opt/exseas_explorer/exseas_explorer/service/exseas_explorer.service /etc/systemd/system/
       systemctl daemon-reload
       systemctl enable exseas_explorer.service

4. Run ``bash deploy.sh`` from the checkout with the privileges needed to
   relabel the files and restart the service. The script creates the
   virtual environment on first use, resets the checkout to
   ``origin/main``, synchronises production dependencies and restarts
   Gunicorn. Keep local changes out of this checkout as the reset
   discards changes to tracked files.

5. On the production SELinux host, if port 8002 is not already labelled
   for HTTP, the port mapping is::

       semanage port -a -t http_port_t -p tcp 8002

6. Configure the Apache virtual host. The HTTP configuration before
   certificate setup uses these directives::

       <VirtualHost *:80>
           ServerName intexseas-explorer.ethz.ch
           ProxyPreserveHost On
           ProxyPass / http://127.0.0.1:8002/
           ProxyPassReverse / http://127.0.0.1:8002/
           RequestHeader set "X-Forwarded-Proto" expr=%{REQUEST_SCHEME}
           UseCanonicalName On
       </VirtualHost>

   Check the virtual host with ``apachectl configtest`` before reloading
   Apache. Check the application separately with
   ``systemctl status exseas_explorer.service`` and
   ``curl -I http://127.0.0.1:8002/``. For startup failures, inspect
   ``journalctl -u exseas_explorer -n 30 --no-pager``.


Setup for development
---------------------

1. Clone Repository

   .. code-block:: console

       $ git clone https://github.com/romatt/exseas_explorer.git
       $ cd exseas_explorer

2. Setup virtual environment

   - **EITHER** set up a new python virtual environment using venv & pip

   .. code-block:: console

       $ python3 -m venv <YOUR_VENV_DIR>
       $ source <YOUR_VENV_DIR>/bin/activate
       $ pip install -U tox-travis
       $ python -m pip install -r requirements_dev.txt
       $ pytest

   - **OR** Set up a new python virtual environment using pyenv & poetry

   .. code-block:: console

       $ pyenv install 3.12.8
       $ pyenv global 3.12.8
       $ poetry env use 3.12
       $ poetry shell
       $ poetry install --all-extras
       $ pytest

Running dash application locally
--------------------------------

For testing purposes, the dash application can be run locally on port 8050. If port 8050 is not available, change the port specified at the very bottom of `exseas_explorer\app.py`.

.. code-block:: console

    $ python exseas_explorer/app.py

or from poetry:

.. code-block:: console

    $ poetry run python exseas_explorer/app.py


Updating the deployment
-----------------------

After merging changes, run the same deployment script from the dedicated
checkout. It checks the service status and prints the most recent log
entries if startup fails::

    cd /opt/exseas_explorer/exseas_explorer
    bash deploy.sh


Credits
-------

This package was created with Cookiecutter_ and the `audreyr/cookiecutter-pypackage`_ project template.

.. _Cookiecutter: https://github.com/audreyr/cookiecutter
.. _`audreyr/cookiecutter-pypackage`: https://github.com/audreyr/cookiecutter-pypackage
