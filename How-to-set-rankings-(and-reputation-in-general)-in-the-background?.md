Rank rules can be run in the background, for instance running a small rake task as part of a cron job. Create a file `lib/tasks/cron.rake` like:

```ruby
task :daily_cron_job => :environment do
  Merit::RankRules.new.check_rank_rules
end
```

Then run `rake daily_cron_job` as part of a daily cron job (or hourly, ow however you need), and it will compute rankings regularly.

They run in the background because rankings are ran on the a whole database scope and not only on some entries, and because they tend to need more information/computing that would take too long to compute as part of an HTTP request.

***

If you configure merit to not check badge/point rules on each request (`checks_on_each_request`) you'll need to check them also in the background. The call for doing so is:

```ruby
Merit::Action.check_unprocessed
```