Welcome to the phpTemplate wiki!

Why are we making this temporary change?
* Provides immediate revenue lift when testing vs TCR Angular App
* Page Speed
* Quicker Implementation for split tests
* Bypass PCI procedure
* Only will be implementing on pre purchase pages ( Article, Survey, Video, OS )


PHP Repositories can be found here by domain name<br>
https://github.com/GoldenHippoMedia#your-repos-filter

OR<br>

https://dashboard.heroku.com/teams/golden-hippo-web/apps

While heroku pipelines are down, if your PHP repos are being served on Heroku, please use the following steps to push
1. Set up heroku as a git remote `heroku git:remote -a yourapp`
2. Push using git push heroku main/master

# If the repo that you're working on doesn't have this themes folder, please help to bring it in.
Theme template here<br>
https://github.com/br1anp4rk718/phpTemplate

![](https://s3.us-west-1.amazonaws.com/cdn.goldenhippo.com/img/phpfolderstructure.png)

### CSS
> `brightcove.css`
> Default styles for brightcove<br>
`colors.css`
> Brand Colors<br>
`fonts.css`
> font imports/declarations<br>
`general.css`
> Breakpoint css rules and common classes we utilize<br>
`networkSpecificBrightCoveCss.php`
> Network based css<br>
`variables.css`
> imports colors.css, fonts.css, and general.css ( only thing you need to import in your php file to have access to these three files is this file )<br>


### JS
> `network.js`
> advertisement vs advertorial - ID to target ( network-adTitle )<br>
> `videoHelpers.js`
> brightcove functions 


PHP Logic that you need to be aware of

* Network Parameter logic ( n=tba )<br>
* Carrying Parameters from page to page<br>
* Mobile/Desktop Redirect Code ( Remove this - Always going to put Mobile and Desktop pages together on one page) <br>
* Try to use old PHP pages - not much has changed since we started using our designs<br>
* Make sure the correct GTM container is on all the PHP pages - ( https://github.com/GoldenHippoMedia/TCR-funnel-set-up/wiki/GTM-Container-per-brand)<br>
* Hardcoding all the product data and links

### Pieces that are required in order for PHP pages to work with TCR/SF

* PHP Configs - https://docs.google.com/document/d/1fNuXlcZ9Z-Tq488XAcdK5bDb2-QhCsVmCT0FAPMoNPM/edit )
* site.js - supports split testing and Funnel Event Tracking ( Lives on TCR App and is being served via GTM container to append the script to the PHP pages )


### Current Apps that support PHP funnels

* ActivatedYou
* Gundry A 
* Gundry B
* UPN

### Deployment

* Pipelines sometimes don't trigger right away for deployments. In order to manually trigger the pipelines, follow these steps
1. https://gitlab.com/GoldenHippoMedia/rke/websites/static-php/ Search the domain
2. Check if the pipeline is already running with your latest commit by navigating to CI/CD -> PIPELINES ( Should say "Running" or "Passed" ) 
![](https://s3.us-west-1.amazonaws.com/cdn.goldenhippo.com/img/pipeline.png)
3. If you want to manually trigger the pipeline, go to REPOSITORY -> BRANCHES and press "UPDATE NOW"
![](https://s3.us-west-1.amazonaws.com/cdn.goldenhippo.com/img/updatenow.png)
4. Once you update, you'll see on the pipeline that it's "Running"

### Clearing Cache

https://dash.cloudflare.com/dd2df2fcc53385a4a22ccfaa2b3a057f/thehealthiestfat.com/caching/configuration

### Git Branches

* Keep naming convention consistent with current best practices ( BOARD-TicketNumber )
* Always branch off master/main
* Nearsure Developers still need to get code approved to merge









