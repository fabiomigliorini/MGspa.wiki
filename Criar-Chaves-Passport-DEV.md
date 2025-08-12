
# Criar Chaves do Servidor
    $ cd /opt/www/MGspa/laravel
    $ ./shell
    $ php artisan passport:keys --force
    Encryption keys generated successfully.

# Criar Chave para MGspa (Quasar)
    $ php artisan passport:client 
    
     Which user ID should the client be assigned to?:
     > 
    
     What should we name the client?:
     > MGspa
    
     Where should we redirect the request after authorization? [https://api-mgspa-dev.mgpapelaria.com.br/auth/callback]:
     > http://api-mgspa-dev.mgpapelaria.com.br/api/quasar/callback
    
    New client created successfully.
    Client ID: 9b43915f-c853-4de3-8e4e-22fdcf1255d4
    Client secret: 7GEKrAY5Pnyc2dx5YzAbTzG6Fg6Gpr7HAcFcKSPp

Colocar as chaves em MGspa/laravel/.env

    ./mudar_env.sh /opt/www/MGspa/laravel/.env SSO_CLIENT_ID_QUASAR 9f9e5cbd-0e48-448d-b622-deed05958d22 
    ./mudar_env.sh /opt/www/MGspa/laravel/.env SSO_CLIENT_SECRET_QUASAR P1XWdtwFLmiSazUgfvJCgrc7XnewbHcMgaxZS5Nc

# Criar Chave para MGsis (Yii)
    $ php artisan passport:client
    
     Which user ID should the client be assigned to?:
     > 
    
     What should we name the client?:
     > MGsis
    
     Where should we redirect the request after authorization? [https://api-mgspa-dev.mgpapelaria.com.br/auth/callback]:
     > http://sistema-dev.mgpapelaria.com.br/MGsis/index.php?r=sso/callback
    
    New client created successfully.
    Client ID: 9b439237-8766-47bf-882a-d47c9ed571b1
    Client secret: a93ZX4DoVEaUgabA8C7bWdzfSmw6u5rEwdzvoU7P

Colocar chave em MGsis/protected/.env.php 

    ./mudar_env.sh /opt/www/MGsis/protected/.env.php SSO_CLIENT_ID 9f9e6188-32e4-4828-872c-67e4962de28b
    ./mudar_env.sh /opt/www/MGsis/protected/.env.php SSO_CLIENT_SECRET aSwydyW7RmZuotyaQhTn9iQjuIwjRtRYUF7OmfhH

# Criar Chave para MGLara
    $ php artisan passport:client
    
     Which user ID should the client be assigned to?:
     > 
    
     What should we name the client?:
     > MGLara
    
     Where should we redirect the request after authorization? [https://api-mgspa-dev.mgpapelaria.com.br/auth/callback]:
     > http://sistema-dev.mgpapelaria.com.br/MGLara/callback
    
    New client created successfully.
    Client ID: 9b4392d7-dee9-4d78-813e-f5c706a5550d
    Client secret: v4qaTo9votc17Tv7cIe5cIMGFgo2NnIMNAEVVYbz

Colocar as chaves em MGLara/.env

    ./mudar_env.sh /opt/www/MGLara/.env SSO_CLIENT_ID 9f9e640d-5631-4a46-a30f-df3db2aafefc
    ./mudar_env.sh /opt/www/MGLara/.env SSO_CLIENT_SECRET EvYlXG1UU9RQf6AKyG4A3ptJnP0wzFPb1NY028m3
    grep SSO /opt/www/MGLara/.env

# Criar Chave para Negocios
    $ php artisan passport:client --password
    
     What should we name the password grant client? [MGspa Password Grant Client]:
     > Negocios
    
     Which user provider should this client use to retrieve users? [users]:
      [0] users
     > 
    
    Password grant client created successfully.
    Client ID: 9b439394-d2e5-47cd-a08e-fdb1857ceebf
    Client secret: mv5No76a9DgFkMqZv5hJTXmYadloMHiyLX535YnP

Colocar as chaves em MGspa/negocios/.env

    ./mudar_env.sh /opt/www/MGspa/negocios/.env CLIENT_ID 9f9e652e-1b97-4f0e-b460-0d202cbecb58
    ./mudar_env.sh /opt/www/MGspa/negocios/.env CLIENT_SECRET zkgVW45Al2042f60lwunIhwhEJVTyLd2wVmnYu9l
    grep CLIENT /opt/www/MGspa/negocios/.env


