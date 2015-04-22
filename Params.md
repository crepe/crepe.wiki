Parameters in Crepe are used in several ways. In your endpoints, any query parameters from the request are available in the `params` object:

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