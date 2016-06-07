You need to enable stage-1 to be able to use `static` declaration:

``` ruby
module Example
  class Application < Rails::Application
    config.react.jsx_transform_options = {
      stage: 1
    }
  end
end
```