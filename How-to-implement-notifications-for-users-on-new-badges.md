[Active Record Observers](http://guides.rubyonrails.org/active_record_validations_callbacks.html#observers) are the tool for the job. You may add your notifications logic in a file named `app/models/badges_sash_observer.rb`. Follows a working example:

```ruby
class BadgesSashObserver < ActiveRecord::Observer
  # A badge_sash has a badge_id, sash_id,
  # and a notified boolean attribute which is false by default
  def after_create(badge_sash)
    # In this case the User model has a `has_merit` call,
    # and so has a sash_id foreign key
    user = User.find_by_sash_id(badge_sash.sash_id)

    # Notifier is a mailer in the app, and has a badge_granted view
    Notifier.badge_granted(badge_sash.badge_id, user.id).deliver

    # And whatever else your app uses for sending notifications!
  end
end
```