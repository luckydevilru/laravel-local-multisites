# Для безпроблемной работы локального https
`find ./sites -name "*-key.pem" -exec chmod 644 {} \;`

# Для мультисайтов для каждого сайта
 - расположение `sites/{{domains}}.loc`
 - `cd sites/{{domain}}.loc && mkcert {{domain}}.loc`
 - `find . -name "*-key.pem" -exec chmod 644 {} \;`
 - в /etc/hosts на компе (не в докере) добавить: `127.0.0.1 {{domain}}.loc`