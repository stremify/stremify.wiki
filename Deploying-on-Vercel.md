# Deploying on Vercel
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fstremify%2Fstremify)

You can easily deploy Stremify on Vercel for free (all you need is a GitHub account and 5-10 minutes).


Once you have clicked on the button above, name your respository and set it to private.
![image](https://github.com/stremify/stremify/assets/53519839/128e290a-e1e8-45cb-8f41-0d8a70c15e2f)

Next, press the deploy button and wait for Stremify to be built, once built you will be redirected to this page. Click on the "Continue to dashboard" button.

![image](https://github.com/stremify/stremify/assets/53519839/1c9af257-6270-4712-9afe-e5955b78e52b)

Go to the settings tab.
![image](https://github.com/stremify/stremify/assets/53519839/8d8a27b0-df0c-46e7-b08a-0b56bc1e8a0f)

Go to "Environment Variables".
![image](https://github.com/stremify/stremify/assets/53519839/e5843253-fcb3-4148-8484-70851500e064)

If you want to scrape English providers, now is the time to register for a TMDB API key, we reccomend following the guide from [movie-web](https://movie-web.github.io/docs/client/tmdb). (**IMPORTANT: The TMDB_API_KEY variable currently requires the TMDB API KEY, not the API Read Access Token.**)

Other than that, here is how you can fill in your environmental vairables. (outdated screenshot, follow configuration page for up-to-date environmental variables)
![image](https://github.com/stremify/stremify/assets/53519839/45c534d8-7569-4db0-b644-edc0a692157e)

Once you filled in your environmental variables, go to deployments.
![image](https://github.com/stremify/stremify/assets/53519839/e7f1cd2e-ddff-4f92-8df7-03b062ad6a80)

Find the latest deployment and click on the "Redeploy" button. (**do not use existing build cache**)
![Screenshot 2024-03-29 at 4 43 26](https://github.com/stremify/stremify/assets/53519839/b0911020-bb6e-4470-ad7d-249060a1c298)

You can now find your instance's URL by going to the Projects tab.
![image](https://github.com/stremify/stremify/assets/53519839/90894f24-cdec-489f-a28d-8c4675574d7c)
