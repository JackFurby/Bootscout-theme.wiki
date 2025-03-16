# Getting your development environment setup

Credit: This guide is based on the steps from Wordpress.org and can be found [here](https://developer.wordpress.org/block-editor/handbook/tutorials/devenv/).

This guide assumes you have conda/anaconda and docker installed on your system.

## Quick start 

1. Clone Bootscout-theme and navigate to the theme directory.

``` sh 
git clone https://github.com/JackFurby/Bootscout-theme.git
cd Bootscout-theme
```

2. Create a conda enviroment

```sh
conda create -n bootscout-theme
```

3. Activate conda enviroment

```sh
conda activate bootscout-theme
```

4. Install Nodejs and update npm
	
``` sh
conda install nodejs
npm install -g npm
```

5. Ensure both `node` and `npm` are installed. If they are each of these commands will print the version number installed.

``` sh
node -v
npm -v
```

6. Install npm packages (including WordPress environment)

``` sh
npm install
```

7. To verify the environment installed run the following. This will print the version installed.

``` sh
wp-env --version
```

8. Start the WordPress development environment. As we are already in the theme directory, the theme will be installed on the local WordPress site but you may need to activate it yourself.

``` sh
wp-env start
```

9. You can access your environment in your browser at: http://localhost:8888/, the default username is `admin` and default password is `password`.
