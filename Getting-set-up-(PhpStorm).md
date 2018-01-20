## Configure Docker in PhpStorm

Docker is configured at `File -> Settings -> Build, Execution, Deployment -> Docker`. Click the green ➕ and add these details:

   **For Linux:**
   * Name: `Docker`
   * Connect to Docker daemon with: `Unix socket`

   **For MacOS:**
   * Name: `Docker`
   * Connect to Docker daemon with: `Docker for Mac` or `Docker Machine` (*if you have VirtualBox installation*)

## Configure PHP

* PHP is configured at `File -> Settings -> Languages & Frameworks -> PHP`
* The `PHP language level` should be set to the recommended version `7.1`
* Click the 3 dots on the right side (*CLI Interpreter*) to open up the `CLI Interpreters` dialog. On that screen click the green ➕  and select `From Docker, Vagrant, VM, Remote...`:
  * Remote: `Docker`
  * Server: `Docker`
  * Image name: `d8_cli:latest`
  * PHP interpreter path: `php`
* Leave the `Visible only for this project` unchecked
* Here is example of configured `CLI`:

![CLI](https://user-images.githubusercontent.com/1918108/35183812-a7c714dc-fdf4-11e7-9a8d-8cdd9492197e.png)

## Configure Xdebug

* Set `XDEBUG_ENABLED=1` in `.docksal/docksal-local.env` in your project
* Apply container configuration with `fin project start` (`fin p start`)
* Xdebug is configured at `File -> Settings -> Languages & Frameworks -> PHP -> Debug`
* Here is example of configured `Xdebug`:

![Xdebug](https://user-images.githubusercontent.com/1918108/35183801-896ffba2-fdf4-11e7-97eb-fa06e2a2aae0.png)

* Under `Preferences > Languages & Frameworks > PHP > Servers` add a new server
* Set `Name` and `Host` to project's virtual host (e.g. **d8.docksal**)
* Map the project directory on the host to `/var/www` on the server
* Here is example of configured `Servers`:

![Servers](https://user-images.githubusercontent.com/1918108/35183822-d93b6b94-fdf4-11e7-9a45-fbcf802f9cb2.png)

## Configure Code Sniffer

* Code Sniffer is configured at `File -> Settings -> Languages & Frameworks -> PHP -> Code Sniffer`
* Click the 3 dots on the right side (*Deployment environment*) to open up the `Code Sniffer` dialog. On that screen click the green ➕  and select `d8_cli:latest` as `Interpreter`
* Here is example of configured Code Sniffer:

![CodeSniffer](https://user-images.githubusercontent.com/1918108/35183873-8c3fd7f2-fdf5-11e7-8911-fd6c27e4b3c2.png)

* Make sure you have enabled `PHP Code Sniffer Validation` at `File -> Settings -> Editor -> Inspections`:

![Inspections](https://user-images.githubusercontent.com/1918108/35183897-e28abf32-fdf5-11e7-8d78-dcfda1af8609.png)


🎉 🎉 🎉 **Congratulations! You are ready!** 🎉 🎉 🎉 


