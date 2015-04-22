## The `params` hash

In your endpoints, any query parameters from the request are available in `params`:

```ruby
module Github
  class API
    namespace :gists do
      # GET /gists/search?q=some+query
      get :search do
        Gist.search(params[:q]) # Gist.search("some query")
      end
    end
  end
end
```

`params` is a HashWithIndifferentAccess, so using `params['q']` would achieve the same result. Keep in mind: Crepe's `params` hash is frozen, as it should contain _only_ user input. If you find yourself wanting to alter what's in params, it should first be moved to a new object.

## Routing

Parameters can also be used to route your endpoint itself:

```ruby
module Github
  class API
    namespace :gists do
      param :id do
        # GET /gists/:id
        get { Gist.find(params[:id]) }
      end
    end
  end
end
```

If you require that your parameter have a certain structure, you can detail this by passing a Hash to `param` instead of a Symbol, where the key is the parameter name and the value is its structure as a Regex:

```ruby
module Github
  class API
    namespace :gists do
      # Allows for both old IDs (auto-incrementing integers) and new IDs (20 character hashes)
      param id: /^(\d+)|([0-9a-f]{20})$/i do
        # Old: GET /gists/2831543
        # New: GET /gists/69eb6c707b6f4a6c1391
        get { Gist.find(params[:id]) }
      end
    end
  end
end
```