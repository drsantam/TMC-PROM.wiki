Pathauto is a contributed module which allows custom URLs to be created for content. By default Drupal assigns paths as [site-name]/node/[autoincrement number] where autoincrement number is the node id in the database. This is of course a security risk as it allows something called node id enumeration. To prevent this we use the Pathauto module to generate automatic patterns for the paths on the site. 

To setup this configuration go to Configuration > URL aliases and navigate to the Patterns tab. In the screenshot below we can see that we have setup the pattern of the path to match the node title. Similiar configuration is possible for other parts of the site like the Media, Taxonomy Terms and User

![image](https://github.com/drsantam/TMC-PROM/assets/10681456/23517fea-6b98-45a9-9719-408e77ac0b34)
