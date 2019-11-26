
This aims to solve a lot of quality of life issues with docker based development and jruby development. Theine can run with a jruby client or an MRI client which significantly decreases load times. You may run into some issues with gem compatibility, also the theine worker process seems to hang occasionally using the MRI client. I was able to run migrations with the MRI client even though the app uses `activerecord-jdbcpostgresql-adapter`

**Sample docker file**
 
[Dockerfile](https://gist.github.com/rwilliams/d8fe29e5e39494272cc8b93cf625b4e7) JRUBY theine client ruby 

[Dockerfile](https://gist.github.com/rwilliams/97fd8802133289c4cb70c4a3de0c8a81) MRI theine client ruby
 - this has user permissions setup for
   [linux](https://vsupalov.com/docker-shared-permissions/), if you're
   using mac or widows just ditch all the user/group stuff and stick
   with root.
 - Also note that we're not installing our gems when we build the image.
   That way we don't have to rebuild when gems are added. see [this](https://anonoz.github.io/tech/2019/03/10/rails-docker-compose-yml.html) for more detail.

 - Note we install the screen, tmux and git packes (and libreadline-dev zlib1g-dev if using MRI).
 - screen is required for Theine.
 - tmux is used because Theine doesn't have a detach option. We could use `theine_server &` but it still sends output to the console occasionally which can be annoying.
 - git because the patched version of [Theine](https://github.com/rwilliams/theine) is only currently available via a git repo and for rbenv if using the MRI client.

**Sample Docker Compose**

[docker-compose.yml](https://gist.github.com/rwilliams/1c35d3fe8bec7ce1f00480b52dd3921b)

**Theine Server Script**

[ts.sh](https://gist.github.com/rwilliams/c0305f3c86869043e562f087018f3bf3) JRUBY theine client ruby

[ts.sh](https://gist.github.com/rwilliams/6eaf4c9a511834073fc5017cc4ed2cf5) MRI theine client ruby 

Just copy this to the root of your app. You'll run it when you run bash in your docker container. I couldn't get tmux to respect the user PATH so I had to reset it inside the tmux session. There is probably a much better way to do this.


**Setup**
 - Make sure to add  `gem 'theine', :git => "https://github.com/rwilliams/theine.git"` to your gemfile in the development group.
 - Build your image `docker-compose build web`
 - Install gems `docker-compose run web bundle`
 - To use Theine you want to run bash on your web service. `docker-compose run bash`
 - Run the theine server `./ts.sh` - This creates a detached tmux instance and starts the theine_server there
 
**Start [using](https://github.com/mrbrdo/theine/blob/master/README.rdoc#using) Theine** 
 - `theine` will basically replace your `rails` command. So rails routes
   becomes `theine routes`.
 - Migrations would be `theine db:migrate` etc.
 - You can probably run your web server like normal with `docker-compose
   up` but you'll want to use theine for migrations/consoles/rake tasks
   etc

**Sample Performance**

`time theine routes` - jruby theine Client

> real    0m7.702s
 
> user    1m49.563s
 
> sys     0m10.085s 
     
**vs**

`time rails routes` - native ruby no theine

> real    0m24.904s
 
> user    1m25.817s
 
> sys     0m6.146s

**vs**

`time theine routes` - MRI theine Client

> real    0m1.854s

> user    1m25.364s

> sys     0m9.491s 







