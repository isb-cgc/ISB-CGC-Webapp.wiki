<a id="templates"></a>

We pulled out the navigation from the `templates/base.html` file into its own file at `templates/share/site_header.html`. This was so that navigation can be shared and edited in a more central location.

In addition, as mentioned previous, we switched to referencing `static/css/style.css` instead of `static/css/main.css`. We also switched the `DOCTYPE` to the HTML5 version away from the deprecated XHTML one.

The base template includes the following blocks for use

 - `page_header` - For including a page header block on the page, as seen on most detail and list pages
 - `content` - As before, this is for the main content
 - `description` - The description for the page. Used in the `<meta>` description tag

<a id="sharing"></a>
### Email Templates

We now have two templates in the sharing folder (`templates/sharing/email_existing_user_share.*`, `templates/sharing/email_new_user_share.*`) for emails. Each of these templates uses simplified HTML compatible with emails and include a `.txt` (plain-text) and `.html` rendering version. This is meant to increase compatibility with email clients and to ensure it renders properly. They are used and sent to users when a user shares projects or other content with someone.

<a id="clientside"></a>
### Client Side Templates

We also have two templates that are being rendered client-side. They exist in the `static/templates/` folder and are rendered that way because the content is created dynamically based on user input. We use the Underscore template rendering in the client to render the content.

<a id="jenkins"></a>
### Jenkins

Jenkins is used to run the User Data processing. The project configuration is fairly simple and should be fairly straightforward.

First, on Jenkins, you need to install the [Any Build Step](https://wiki.jenkins-ci.org/display/JENKINS/Any+Build+Step+Plugin) plugin. You can do this through the Manage Plugins area in the Jenkins Configuration. I'd also recommend installing the [Rebuild](https://wiki.jenkins-ci.org/display/JENKINS/Rebuild+Plugin) but it's not strictly required.

Once you have that installed, you can create a new freestyle project (New Item > Freestyle Project). The build will have the following settings:
 1. The build is parameterized
    - It will take 3 parameters
    - `config.json` - A file parameter
    - `SUCCESS_POST_URL` - a string parameter
    - `FAILURE_POST_URL` - a string parameter
 2. Restrict where the project can be run
    - Create a new machine to attach to Jenkins and set it up with everything needed to run the User Data Processing script
    - Attach it to Jenkins as a node that has a label that this job is restricted to
 3. Set it up to pull down the git repository [User Data Processing](https://github.com/isb-cgc/User-Data-Processor)
 4. Allow triggering builds remotely
 5. For the build steps, run the User Data Processing on the config.json file (e.g. `python user-data-processor.py config.json`)
 6. For the post-build actions, add a Flexible Publish step.
    - Add a conditional step to run when the build is successful that does a shell command to `curl $SUCCESS_POST_URL`
    - Similarly, add a conditional step to run when the build failed that does `curl $FAILURE_POST_URL`

Then you can setup your [environment variables](#env) and turn on processing and it will start processing data. Jenkins will handle queuing jobs and you can add more nodes to run the code if you need to handle more jobs.