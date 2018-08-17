1. Submit your changes as a PR to Localvox/vivialconnect-php
2. When ready to release, make sure to update the version number in composer.json and in src/VivialConnect/Common/Config.php
3. Make a PR from Localvox/vivialconnect-php to Vivialconnect/vivialconnect-php
4. After merging it, create a new tag with the updated version number (make sure to prefix with 'v')
5. Go to the page for vivialconnect/sdk on Packagist (https://packagist.org/packages/vivialconnect/sdk) and hit "update", which should make the new version pop up (I haven't figured out how to get auto-update working, but this is easy enough)