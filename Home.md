# Sublime remote configurations.

link --> https://packagecontrol.io/installation

link-->  https://wbond.net/sublime_packages/sftp/usage


Click the Preferences > Browse Packages… menu
Browse up a folder and then into the Installed Packages/ folder
Download Package Control.sublime-package and copy it into the Installed Packages/ directory
Restart Sublime Text

ctrl+shift+p
Package contral Install package 
give sftp
or
sublime -> prefernces -> install packages --> sftp --> enter
it will install the sftp package

File > SFTP/FTP-> Setup Server

{
    // The tab key will cycle through the settings when first created
    // Visit http://wbond.net/sublime_packages/sftp/settings for help
    
    // sftp, ftp or ftps
    "type": "sftp",

    "sync_down_on_open": true,
    "sync_same_age": true,
    
    "host": "hostname/ip",
    "user": "root",
    "password": "****",
    "port": "22",
    
    "remote_path": "/root/",
    //"file_permissions": "664",
    //"dir_permissions": "775",
    
    //"extra_list_connections": 0,

    "connect_timeout": 30,
    //"keepalive": 120,
    //"ftp_passive_mode": true,
    //"ftp_obey_passive_host": false,
    //"ssh_key_file": "~/.ssh/id_rsa",
    //"sftp_flags": ["-F", "/path/to/ssh_config"],
    
    //"preserve_modification_times": false,
    //"remote_time_offset_in_hours": 0,
    //"remote_encoding": "utf-8",
    //"remote_locale": "C",
    //"allow_config_upload": false,
}

save -> sftp.json

file --> SFTP Browse server --> to open application

