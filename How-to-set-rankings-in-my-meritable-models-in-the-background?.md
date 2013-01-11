Rank rules can be run in the background, for instance running a small rake task as part of a cron job. Create a file `lib/tasks/cron.rake` like:

```ruby
task :daily_cron_job => :environment do
  Merit::RankRules.new.check_rank_rules
end
```

Then run `rake daily_cron_job` as part of a daily cron job (or hourly, ow however you need), and it will compute rankings regularly. They are separated because rankings changes/computing tend to need more information, that would take too long to compute as part of an HTTP request.