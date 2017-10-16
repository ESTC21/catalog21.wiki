
The catalog is deployed using capistrano, and can be deployed to either
a staging server (edge) or a production server. The configuration for each
host is found in config/site.yml at the bottom of the file. Fill
in the necessary data for each site. To complete this section, you
must have a user created on the target host which will run the catalog.
That user must have full read/write permissions on the install directory.
Additionally you must generate an ssh key-pair on your development machine and
install it on the target host. Add an entry in your ~/.ssh/config file for
each host. Example:

    Host edge-catalog
       Hostname 128.128,128,128
       User collex
       Port 22
       IdentityFile ~/.ssh/edge-collex


1. First time deployment has a few extra setup steps
  1. Copy Capfile.example to Capfile
  2. Copy config/deploy.rb.example to config/deploy.rb
  3. Modify config/deploy.rb to suit your needs.
  4. Setup common structures on the host, run `cap edge_setup` or `cap prod_setup`
	5. Login to the host and navigate to the install directory.
	6. From there, cd into shared/config.
	7. Fill in the template database.yml and site.yml
	8. Startup mysql and create the database 'collex_catalog_production'
2. After this setup, each subsequent deployment is accomplished by running `cap menu`
	 It will present you with a menu to pick a destination of edge or production
	 After you make the selection, deployment will begin.