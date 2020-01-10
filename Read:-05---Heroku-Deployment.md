I would like to discuss scaling for Heroku. I think it is important to mention that scaling refers to just adding more servers to the application. This will allow your application to run smoother despite an increase in traffic. To be able to scale Heroku you will first need to know how many dynos are running. You can check this by putting in $ Heroku ps. Your app will be in free dyno, these will not run indefinitely. They will enter sleep mode if they do not receive traffic. This in turn will cause a brief delay when the first request comes in. Scaling is really straight forward, you simply change how many dynos are running. You can see listed below an example from https://devcenter.heroku.com/articles/getting-started-with-nodejs#scale-the-app on how this will look.

$ heroku ps:scale web=0

$ heroku ps:scale web=1


