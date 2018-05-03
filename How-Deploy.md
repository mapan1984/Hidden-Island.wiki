## heroku
    
    $ heroku maintenance:on
    $ git push heroku master
    $ heroku run python manage.py deploy $ heroku restart
    $ heroku maintenance:off

## docker
    
    $ python3 -m venv .venv
    $ source .venv/bin/activate
    $ pip3 install -r requirements/common.txt
    $ python3 create_postgres_dockerfile.py
    $ docker-compose build
    $ docker-compose up -d

