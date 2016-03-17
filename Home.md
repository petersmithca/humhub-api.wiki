# [HumHub](https://github.com/humhub/humhub) Api

This module is for HumHub Version 0.20 (Yii 2) and greater and cannot be used with HumHub Version 0.1x (Yii 1.1)

## Description

This module implements a RESTful API for Humhub installations.  Returning JSON or XML, developers can make use of
the end points to create applications, implement combined logins, create AJAX web applications, etc.

Only core module access is supported, not optional plugins.

All api calls require an access token (api_key).  Access granted via the admin panel via database authentication.