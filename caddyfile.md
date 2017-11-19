Hopefully this example implemenation will help you.

```
<domain name>,
<domain name>,
localhost:<port> {
  tls off
  gzip

  # serve the built client application
  root packages/screenerClient/dist

  # hand off these requests to the api-server
  proxy /api localhost:3000
  proxy /protected localhost:3000

  # admin api actions are controlled by basic auth
  basicauth /protected <admin_username> <admin_password>

  # remove /elastic so that the query works with elasticsearch
  proxy /elastic localhost:9200 {
    without /elastic
  }

  # protect the elastic route -- this lets you get to the database from the outside
  basicauth /elastic <elasticsearch_username> <elasticsearch_password>

  rewrite /home to /index.html

  
  # the following is likely a poor attempt at doing a "deep link" into the application
  # without rewrite the request is for a non-existent resource due to client side rendering
  # I'm sharing my deepest secrets. Don't judge me.
  rewrite /browse-programs {
    r  (\w+)
    to /index.html?path=browse-programs&subPath={1}
  }

  rewrite /about {
    to /index.html?path=about
  }

  rewrite /master-screener/questions {
    to /index.html?path=master-screener&subPath=questions
  }

  rewrite /master-screener/results/details {
    r  (\w+)
    to /index.html?path=master-screener&subPath=results&detail={1}
  }

  rewrite /master-screener/results {
    to /index.html?path=master-screener&subPath=results
  }

  rewrite /quick-links {
    to /index.html?path=quick-links
  }

  rewrite /admin {
    to /index.html?path=admin
  }

  errors {
    404 /index.html
  }
}
```