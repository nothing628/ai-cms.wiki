# Welcome to the ai-cms wiki!

## Introduction

AI-CMS is 

## Installation

    git clone https://github.com/nothing628/ai-cms.git
    cd ai-cms
    composer install
    php artisan migrate --seed

### Install asset (Js, Css, etc)

    npm install
    gulp --production

### Disable https redirect
Comment line at public/.htaccess

    #RewriteCond %{HTTPS} off
    #RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]


default user (admin@admin.com:admin)
