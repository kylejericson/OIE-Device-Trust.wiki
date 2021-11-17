Welcome to the OIE-Device-Trust wiki!

Step 1. Create your SCEP profile in Jamf Pro.\
Step 2. Make sure to set the Level to User Level\
Step 3. Click the download button in Jamf to download this profile.\
Step 4. Open this profile with BBEdit and copy the contents.\
Step 5. Paste them into this script (Okta device trust.sh) between the DATA=‘ ’\
Step 6. Edit this in the script (Okta device trust.sh) to this:\	
<pre><code><string>CN</string></code></pre>
<pre><code><string>’"$NAME"'</string></code></pre>
Step 7. Upload this script to Jamf Pro and deploy.\
Step 8. Users will have to double click the mobileconfig file this creates on their desktop to install this.\
Step 9. Done\
