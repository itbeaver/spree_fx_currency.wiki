Due to https://github.com/itbeaver/spree_fx_currency/issues/26

There are two ways:
- using [rufus-scheduler](https://github.com/jmettraux/rufus-scheduler)
- using [whenever](https://github.com/javan/whenever)

### Using `rufus-scheduler`

Setup gem and add initializer like this:

```ruby
# config/initializers/scheduler.rb

require 'rufus-scheduler'

s = Rufus::Scheduler.singleton

s.every '1d' do
  if Spree::FxRate.fetch_fixer
    Rails.logger.info "FxRates fetch: success"
  else
    Rails.logger.warn "FxRates fetch: problem"
  end
end
```

Note that using `rufus-scheduler` works well with single-process Ruby servers like Webrick and Thin. More at https://github.com/jmettraux/rufus-scheduler

### Using `whenever` (cron)

Setup gem and add schedule like this:

```ruby
# config/schedule.rb

every 1.day, :at => '4:30 am' do
  runner "Spree::FxRate.fetch_fixer"
end
```

Note that it's need to update crontab using `whenever`. More at https://github.com/javan/whenever