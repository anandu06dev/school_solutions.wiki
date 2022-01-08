Welcome to the school_solutions wiki!

http://localhost/tutorial/multi-container-apps/

docker run -dp 3000:3000 YOUR-USER-NAME/getting-started


C:\angular-workspace\dockers\multi-container>docker network create schoolSolutions
9fe71a52be141d19e099870a3f3f8a09ae5c5e395153eef4c98ffdaa02eddbfe




docker run -d \
    --network schoolSolutions --network-alias mysql \
    -v app_schl_dev-data:/var/lib/mysql \
    -e MYSQL_ROOT_PASSWORD=secret \
    -e MYSQL_DATABASE=app_schl_dev \
    mysql:5.7