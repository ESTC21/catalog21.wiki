1. Download this project to your local development area.
2. Copy config/database.example.yml to config/database.yml.
3. Copy config/site.example.yml to config/site.yml.
4. Modify those two files to suit your server and your needs. There are comments in them.
5. The first time you run, you will have to run `bundle install`.
6. Create and migrate the database with the standard rake commands.
7. If you are running an instance of solar locally, you can control it with `rake solr:start` and `rake solr:stop`.
8. Launch the server with `rails s -p 3001`. This will launch the catalog
   and it will listen for connections on port 3001.
9. To create an admin user for the catalog, run `rake users:create`