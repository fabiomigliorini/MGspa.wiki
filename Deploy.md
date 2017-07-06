## Acessar o servidor

```
ssh srvmig05@192.168.1.205
```

## Baixar atualizações

```
cd /var/www/MGspa/
sudo git pull origin master
```

## Deploy SPA

```
cd mg-vue/
sudo npm install
sudo npm run build
```

### Atualizar fila laravel

```
cd ..
cd mg-laravel/
sudo php artisan queue:restart
```


