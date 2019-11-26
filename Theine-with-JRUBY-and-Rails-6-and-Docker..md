This aims to solve a lot of quality of life issues with docker based development and jruby development.

**Sample docker file** 

this has user permissions setup for [linux](https://vsupalov.com/docker-shared-permissions/), if you're using mac or widows just ditch all the user/group stuff and stick with root. Also note that we're not installing our gems when we build the image. That way we don't have to rebuild when gems are added. see [this](https://anonoz.github.io/tech/2019/03/10/rails-docker-compose-yml.html) for more detail.

[Dockerfile](https://gist.github.com/rwilliams/d8fe29e5e39494272cc8b93cf625b4e7) 
 
Note we install screen, tmux and git. 
screen is required for Theine. 
Tmux is used because Theine doesn't have a detach option. 
git because the patched version of [Theine](https://github.com/rwilliams/theine) is only currently available via a git repo.



**Sample Docker Compose**

[docker-compose.yml](https://gist.github.com/rwilliams/1c35d3fe8bec7ce1f00480b52dd3921b)

**Theine Script**

[ts.sh](https://gist.github.com/rwilliams/c0305f3c86869043e562f087018f3bf3) Just copy this to the root of your app. You'll run it when you run bash in your docker container. I couldn't get tmux to respect the user PATH so I had to reset it inside the tmux session. There is probably a much better way to do this.


**Usage**

Make sure to add  `gem 'theine', :git => "https://github.com/rwilliams/theine.git"` to your gemfile in the development group.

Build your image `docker-compose build web`

Install gems `docker-compose run web bundle`

To use Theine you want to run bash on your web service. `docker-compose run bash`

Run the the theine server `./ts.sh` - This creates a detached tmux instance and starts the theine_server there
 
Start [using](https://github.com/mrbrdo/theine/blob/master/README.rdoc#using) Theine - `theine` will basically replace your `rails` command. So rails routes becomes `theine routes`. Migrations would be `theine db:migrate` etc. You can probably run your web server like normal with `docker-compose up` but you'll want to use theine for migrations/consoles/rake tasks etc

**Performance**

`time theine routes`

real    0m9.534s

user    1m58.733s

sys     0m9.332s

**vs**

`time rails routes`

real    0m36.330s

user    1m54.110s

sys     0m8.094s



