# llgmusic.net
Public files of http://llgmusic.net website 

The site is the `public/` folder: the web server serves that folder only, so
the repository's own files (`.git`, this README) are never published.

# Launch locally

```sh
go install github.com/llgcode/httpredirect
cd public
httpredirect
```

# Update the site on the server

```sh
cd /srv/web/llgmusic.net && git pull
```
