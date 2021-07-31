# Getting your development environment setup

Credit: This guide is based on the steps from Wordpress.org and can be found [here](https://developer.wordpress.org/block-editor/handbook/tutorials/devenv/).

## Quick start 

1. Download Node Version Manager (nvm)
	
``` sh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash
```

2. Quit and restart terminal

3. Install the long-term support (lts) version of node.

``` sh
nvm install --lts
```

4. Ensure both `node` and `npm` are installed. If they are each of these commands will print the version number installed.

``` sh
node -v
npm -v
```

5. To get you local WordPress site running you can go a number of routes. We will be using Docker which you will need to install before going any further. Once complete the next step is to install the WordPress environment tool.

``` sh
npm -g install @wordpress/env
```

To verify the environment installed run the following. This will print the version installed.

``` sh
wp-env --version
```

6. If not already done so you should now clone and navigate to the theme directory.

``` sh 
git clone https://github.com/JackFurby/Bootscout-theme.git
cd Bootscout-theme
```

7. Start the WordPress development environment. As we are already in the theme directory this will be installed on the local WordPress site but you may need to activate it yourself.

``` sh
wp-env start
```

8. You can access your environment in your browser at: http://localhost:8888/, the default username is `admin` and default password is `password`.
