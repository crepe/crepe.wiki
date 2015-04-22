To make your API more explorable, Crepe will also automatically respond to HEAD for all GET routes, and OPTIONS for _all_ routes. For example, given this API:

```ruby
module Github
  class API < Crepe::API
    let(:current_user) { User.authorize!(request.headers['Authorization']) }

    namespace :gists do
      get { Gist.limit(30) }
      post { Gist.create(params[:gist]) }

      get(:starred) { current_user.starred_gists }
    end
  end
end
```

You could make these requests:

```bash
curl --include -X HEAD http://localhost:9292/gists/starred
HTTP/1.1 200 OK
# ...

curl --include -X OPTIONS http://localhost:9292/gists
HTTP/1.1 200 OK
Allow: OPTIONS, GET, POST
# ...
```

HEAD will run the request but discard any response body. OPTIONS will populate an HTTP `Allow` header that contains a comma-delimited list of acceptable HTTP verbs for the requested URL path.