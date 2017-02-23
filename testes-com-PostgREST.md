temparariamente em  http://pg.jats.science/

## Conferindo ambiente

```sh
ps -ux | grep postgrest
  # returns the pid, with some description with date and the command (ex. ./postgrest postgrest.conf)
ls /etc/nginx/sites-available
  # shows the pg Nginx cofiguration file.
  # ... edit with nano and run service nginx restart
psql -h localhost -U postgres restest
  # to check tables... ex. 
  # select issn_l, count(*) as n from lib.issn_l group by 1 having count(*)>3 order by 2 desc;
```

## Rodando queries

* http://pg.jats.science/urn:issn:2550839/isC
* http://pg.jats.science/urn:issn:2550839/isc
* http://pg.jats.science/urn:issn:0007122/isC
* http://pg.jats.science/urn:issn:2550840/isC
* http://pg.jats.science/urn:issn:2550839/isN
* http://pg.jats.science/urn:issn:2550839/N2C
* http://pg.jats.science/urn:issn:2550840/n2c
* http://pg.jats.science/urn:issn:1525003/N2Ns
* http://pg.jats.science/urn:issn:2550839/N2Ns
* http://pg.jats.science/urn:issn:0007122/N2Ns
* http://pg.jats.science/urn:issn:1096756/N2Ns

## Configurações NGINX

```


