# Publicação do serviço web
## Nível escolhido
Nível 1 - Essencial
## Rota escolhida
Apache
## Página criada
index.html
## Local de publicação
/Library/WebServer/Documents/ (diretório padrão do Apache no macOS)
## Comandos principais utilizados
sudo apachectl start
sudo cp site/index.html /Library/WebServer/Documents/index.html
curl http://localhost
## Resultado obtido
A página foi publicada e ficou acessível em http://localhost.
## Limitações encontradas
Usei macOS em vez de Linux, por isso o diretório de publicação é /Library/WebServer/Documents/ e não /var/www/html/.
