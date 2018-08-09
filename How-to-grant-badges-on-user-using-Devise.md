
### On Devise registration, without confirmation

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

Note that this works if user is not required to confirm it's account before signing in (confirmable devise module). Related issue: https://github.com/tute/merit/issues/164.
____

### After the confirmation action

1- Define the badge in `config/initializers/merit.rb`

2- Add to `app/models/merit/badge_rules.rb`:
```ruby
# Note: long line! Be sure to scroll
grant_on 'users/confirmations#show', badge: 'your-badge-name', model_name: 'User', to: :itself do
  User.count <= 100
end
```

3- Override Devise `ConfirmationsController`. Add in the `devise_for` call in `config/routes.rb`:

```ruby
devise_for :users, controllers: { confirmations: 'users/confirmations' }
```

4- Add a file `app/controllers/users/confirmations_controller.rb`:

```ruby
class Users::ConfirmationsController < Devise::ConfirmationsController
  def show
    super
    @confirmation = resource # Needed for Merit / Must be AFTER the super
  end
end
```

Done ! :)