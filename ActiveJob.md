Rails 4.2 introduced ActiveJob, a standard interface for job runners. Here is how to use Resque with ActiveJob.


* Set Resque as queue adapter in `config/application.rb`.

`config.active_job.queue_adapter = :resque`

* In your `Rakefile` add the following to access resque rake tasks

`require 'resque/tasks'` 

* Change your job class to inherit from `ActiveJob::Base`:
```ruby
class Archive < ActiveJob::Base
  queue_as :default

  def perform(repo_id, branch = 'master')
    repo = Repository.find(repo_id)
    repo.create_archive(branch)
  end
end
```

* Run the following in console (otherwise your workers will not start (just pending))

`QUEUE=* rake resque:work`