1. Add config.local file with local Changes
2. signup/portVocTest - create and change its permission to 777
3. php/planStat - create and change its permission to 777
4. smf/settings.php - change url related stuff
5. editor/audio_api - check if server xml exist
6. editor/audiolist - chmod 777
7. phpfreechat-2 - LoadModule rewrite_module modules/mod_rewrite.so and AllowOverride All. Change this property in httpd.conf file on server. 

8. on talesdemo - etc/httpd/conf.d/langlearn.conf - it should have forwarding for llgui, media, useraudiofor new server

9. Media folder should be named based on server name 'nlt02_media'

10. setlocale(LC_ALL, 'fr_CA.utf-8');


