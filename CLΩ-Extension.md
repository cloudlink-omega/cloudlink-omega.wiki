# Extension
This is a brief, *work-in-progress* guide on using the extension. **Please be aware that CL Omega is still under development, and the extension may change over time.**

## Loading the extension
1. Download the latest copy of the client extension [here.](https://github.com/MikeDev101/cloudlink-omega/blob/0.1.0/client/cloudlinkomega_turbowarp.js)
2. Open [Turbowarp Editor.](https://turbowarp.org/editor) (**Turbowarp Desktop is currently NOT supported**)
3. Open the Extensions menu:

![extensions menu icon](https://github.com/MikeDev101/cloudlink-omega/assets/12957745/09b90d33-abff-4860-9ded-93a0c306a130)

4. Click on Custom Extension:

![custom extension button](https://github.com/MikeDev101/cloudlink-omega/assets/12957745/059f6757-7f87-41f0-ad5e-217f5ce11221)

...and select the extension file. **Make sure that the extension is NOT sandboxed.**

![select extension menu](https://github.com/MikeDev101/cloudlink-omega/assets/12957745/63a6d778-31a9-4887-9e92-3ae74d487325)

5. Click load. You're done!

## How to register an account
To register an account, use this block:

![register account block](https://github.com/MikeDev101/cloudlink-omega/assets/12957745/399d5124-d9e6-4b9c-b151-2279fb9855cd)

...and fill in the parameters accordingly. 

* The username must be at least 3 characters long, and no longer than 20.
* The password must be at least 8 characters long, and no longer than 128.
* A valid email address must be provided.

**Run the block, and check the inspect console for results.**

## How to connect and login
To login using your credentials you'll need to connect to a game and use the login block:

![connect and login blocks](https://github.com/MikeDev101/cloudlink-omega/assets/12957745/8a311ea7-a0bd-4a99-bc3d-016eb445f4db)

...fill in the parameters accordingly (*Provided game is a test game ID*).

**Check the inspect console for results.**

Upon successful login, you will be provided with a session token that can be read from this block:

![session token block](https://github.com/MikeDev101/cloudlink-omega/assets/12957745/7a8f16ea-3254-44f5-afb2-687807cef029)

At any time, you can disconnect and reconnect without needing to re-login by using the token authentication block:

![login with token block](https://github.com/MikeDev101/cloudlink-omega/assets/12957745/54162c17-d6a4-4738-a690-77328c095ff1)

You can save/load the session token any way you like (*Try to keep it safe!*). **Just be aware that the token will expire after 24 hours.**