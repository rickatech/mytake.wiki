This is a VERY light framework to allow multi-user login against a simple account records flat file.  Once logged in subsequent page requests track logged in user via classic session.

This project was preceded by single user super admin [bog](http://www.zaptech.com/software/bog/) project.

Requires
- [mobiledetect](http://mobiledetect.net/)

index.php (as 2015?)
    
    <?PHP
    include 'mobile_detect/Mobile_Detect.php';
    $detect = new Mobile_Detect;    //  Include and instantiate the class.
    include 'mytake/session.php';
    include "config.php";
    include "mytake/mytake.php";
    include "mytake/detect_dev.php";
    session_detect();
    $login_form = 'login disabled';
    login_state($login_form, $zt_mytake);  //  This render login form, upper right

    /*  URL routing code place here  */
    if (isset($_GET['tag']) ...

    <HTML>
    <script type="text/JavaScript" src="base.js"></script> 
    <HEAD>
    <TITLE>...</TITLE>
    <LINK rel="stylesheet" type="text/css" href="base.css">
    </HEAD>
    <BODY>
    </BODY>
    </HTML>

config.php (as 2015?)
    
    <?PHP
    $version = 'v0.0.2';
    $home_url = '/';
    $actv_url = 'http://mytake.zaptech.com/';

    //  bog settings (optional, see bog project)
    $edit_url =  'https://blog.zaptech.com/?file=mytake/';
    $edit_urla = 'https://blog.zaptech.com/?area=1&file=mytake/';

    //  image gallery (optional, see gfx gallery project)
    $gfx_gallery = $home_url.'gfx.php';
    $gfx_catalog = 'https://blog.zaptech.com/?file=data&area=1';

    //  declare location flat file store for account and other content lookups
    $data_dir = '/Users/fredness/zaptech/blog/content/mytake';
    $login_data = '/profiles_dev.txt';  //  use flat file for user account record
    $catalog_data = $data_dir.'/data_cp';
    
    $zt_mytake = true;  //   hint to use minimal login format 

    const DESK_WIDTH_MIN = 1024;
    const DESK_WIDTH_PAD =  144;
    
    //  toggle targeted features
    const FEATURE_COOK =   1;       //  enabled cookie to remember username
    const FEATURE_PROFILE = 2;      //  login user name has javascript profile call
    $feature_mask = FEATURE_COOK | FEATURE_PROFILE;
    
    //  toggle debug output
    const DEBUG_DISPSIZE =      1;  //  show screen/window size diminsions
    const DEBUG_MOBILE_ADMIN = 2;   //  override hiding admin links for mobile
    $debug_mask = DEBUG_MOBILE_ADMIN;
    
    //  cookie customization/enable
    $cookie_expire = 120;   //  1 min (rather short for testing), make 1 week for production?
    $cookie_url = '.zaptech.com';  ?>

Tutorial

    [ stay tuned ]