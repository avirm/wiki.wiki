In .ssh, create an empty folder: 

    mkdir tmp

In your $HOME/.ssh/config file, add the following lines at the beginning: 

    ControlMaster auto
    ControlPath   <path_to_home>/.ssh/tmp/%h_%p_%r

The first time you do a ssh <host>, you will have to give your password. If the connection stays open, you can do ssh or scp without having to retype your password.
