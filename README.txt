MATH CROSS WEBSITE (landing page + privacy policy) - deploy on Vercel like your other game sites

1) Put this folder in a new GitHub repo, e.g. GAmiqZoyt/mathcross-site
2) vercel.com -> Add New -> Project -> import the repo -> Deploy (no build settings needed)
3) Your URLs will be:
     https://<project>.vercel.app/          (landing page)
     https://<project>.vercel.app/privacy   (privacy policy -> paste this in Play Console)
4) app-ads.txt: if you use THIS site as the "Website" in the Play listing, copy your existing
   app-ads.txt (the same LevelPlay seller list from mindrivals-site) into this folder and redeploy.
   If you put https://mindrivals-site.vercel.app as the website instead, nothing to add.
