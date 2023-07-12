In order to simplify installation, the project has been created to use Docker to install Drupal and the database. The following are the steps to be followed for installation
1. Use the dockerfile at https://github.com/drsantam/prom/tree/main to create the docker image or use the drupal docker image available at the following gitlab URL: https://registry.gitlab.com/chavi/prom/prom:latest 
2. The docker compose is available at https://github.com/drsantam/prom/tree/main Note that the docker compose file defines a external network called prom_network which allows the drupal container to communicate to the mysql database container. It also defines two docker volumes viz. promsite to hold the promsite data and promdb to persist the database. Note that the database is a mysql database. You can modify these names.
3. Running docker compose will install the latest drupal version with the following contributed modules:
* Entity label:  'drupal/auto_entitylabel:^3.0' # Allow creation of automatic node titles. 
* Token:  'drupal/token:^1.12' # Install token module
* Profile:  'drupal/profile:^1.7' # Allow creation of patient profiles
* Webform:  'drupal/webform:^6.2@beta' # To provide webform functionality
* Webform content creator:  'drupal/webform_content_creator:^4.0' # Allows creating content entities from webform submission.
* Dropdown language Selector: 'drupal/dropdown_language:^4.0' # To add a better dropdown language selector
* Entity: 'drupal/entity:^1.4' 
* Entity Print:  'drupal/entity_print:^2.13' # To add an print PDF option for webform
* Paragraphs: 'drupal/paragraphs:^1.15' # To create custom content 
* Layout Paragraphs: 'drupal/layout_paragraphs:^2.0' # To use layout builder with paragraphs
* SMTP: 'drupal/smtp:^1.2' # To send emails via sendinblue
* Group:  'drupal/group:^3.1' # To enable group feature
* Charts: 'drupal/charts:^5.0' # To make charts
* Views Reference Field: 'drupal/viewsreference:^2.0@beta' # Add views reference field
* Flipped Table: 'drupal/views_flipped_table:^2.0' # Create flipped tables for longitudinal patient data.
* Views Add Button: 'drupal/views_add_button:^2.0' # To create the add patient functionality in group pages
* Webform views integration: 'drupal/webform_views:^5.1' # To add functionality of webform with views
* Role Delegation:  'drupal/role_delegation:^1.2' # To ensure doctors and coordinators can assign roles to patients
* Super login:  'drupal/super_login:^2.1' # To use superlogin with drupal 
* Login Redirect Per Role: 'drupal/login_redirect_per_role:^1.9' # To ensure patients are redirected to the correct page after logging in
* Pathauto: 'drupal/pathauto:^1.11' # Install pathauto to ensure that readable paths are present. 
* Masquerade: 'drupal/masquerade:^2.0@RC' # To install masquarade module
* Password Policy: 'drupal/password_policy:^4.0' # Secure password check and automatic password expiration
* Views Autocomplete Filter: 'drupal/views_autocomplete_filters:^1.4' # Add autocomplete filter support for views filter to filter by usernames
* Views conditional: 'drupal/views_conditional:^1.5' # Allow creating conditional statements in Views
* Views exposed filter blocks: 'drupal/views_exposed_filter_blocks:^1.3' # Allows views exposed filters to be placed in blocks in layout manager
* Permissions by term : 'drupal/permissions_by_term:^3.1' # Allow an alternative permission system
* Clientside validation : 'drupal/clientside_validation:^4.0' # Allow webform cards to work
* Views Bulk Operations: 'drupal/views_bulk_operations:^4.2' # Allow bulk operations on view results. 
* Administer Users by Role: 'drupal/administerusersbyrole:^3.4' # Allows specific roles the create user and edit accounts with defined roles 
4. All modules will be available under web > modules > contrib subdirectory. 
5. Ensure the .env file is present with the following environment variables during docker-compose up command:
* MYSQL_ROOT_PASSWORD
* MYSQL_DATABASE
* MYSQL_USER
* MYSQL_PASSWORD
* DRUPAL_DATABASE_USER
* DRUPAL_DATABASE_PASSWORD
* DRUPAL_DATABASE_NAME
6. This will bring up the website on the port 8086 as defined in docker compose file. Note in CHAVI a reverse proxy is used to point the user typing the url prom.chavi.ai to the 8086 port. 
7. Please complete site installation by navigating to the URL - in this case prom.chavi.ai. Please note that the host name of the drupal database should be changed from localhost to prom_db in the advanced setting during the installation step. Rest of the values should match the environment variable. Complete the installation by creating an administrator account with relevant password, site name, site email address and choose to get updates on the available updates. 
