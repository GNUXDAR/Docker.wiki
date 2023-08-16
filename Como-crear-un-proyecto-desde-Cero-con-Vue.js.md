# Para crear un proyecto desde Cero con Vue.js

    $ docker build -t vuejs .
    $ docker compose up -d
    $ docker run -it --rm -v $(pwd):/app vuejs

    $ vue create basic-vue
    $ cd basic-vue/
    $ npm run serve

      App running at:
        - Local:   http://localhost:8080/ 
        - Network: http://172.17.0.2:8080/

## vuejs
Este es el nombre de la imagen que le he dado en este caso

## basic-vue
Este es el nombre del proyecto vue