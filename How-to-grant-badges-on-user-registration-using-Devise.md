1- Define the badge in `config/initializers/merit.rb`:

```ruby
Merit::Badge.create!(
  id: 1,
  name: 'just-registered'
)
```

2- Add to `app/models/merit/badge_rules.rb`:

```ruby
grant_on 'users/registrations#create', badge: 'just-registered', model_name: 'User'
```

3- Override Devise `RegistrationsController`. Add in the `devise_for` call in `config/routes.rb`:

```ruby
devise_for :users, controllers: { registrations: 'users/registrations' }
```

4- Add a file `app/controllers/users/registrations_controller.rb`:

```ruby
class Users::RegistrationsController < Devise::RegistrationsController
  def create
    @user = build_resource # Needed for Merit
    super
  end

  def update
    @user = resource # Needed for Merit
    super
  end
end
```

Done!

____

Note that this works if user is not required to confirm it's account before signing in (confirmable devise module). Related issue: https://github.com/tute/merit/issues/164.