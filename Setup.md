1. Clone repository `git clone git@github.com:szemek/we-can-do-it.git`
2. Go to directory `cd we-can-do-it`
3. Install dependencies `bundle install`
4. Set up database `rake db:migrate` or `rake db:schema:load`
5. Set up MongoDB

### MongoDB setup | example
1. Download the newest version from: http://www.mongodb.org/downloads
2. Extract
3. Change directory name `mondodb-VERSION` to `mongodb` and move your directory to `/opt`
4. Add following entry to `~/.bashrc` (or `~/.zshrc`): `PATH=$PATH:/opt/mongodb/bin`
5. Create `~/.mongodb` directory
6. Run: `mongod --dbpath ~/.mongodb`

### Working with project
When you work with project remember to have these things running:  
1. Rails server (required)  
2. MongoDB (optional, required for chat)