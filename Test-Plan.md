## Setup

Below are instructions on how to install awscli-login for manual testing in a Unix environment. If you are performing testing on a Windows environment you may want to use a docker container for testing. All the instructions and examples below were tested in a Python docker container.

```
$ docker run -it --rm python bash
```

1. First install and activate a virtual environment
    ```
    # pip install virtualenv
    # virtualenv venv
    # source venv/bin/activate
    (venv) #
    ```
2. Install awscli-login

    If you want to test the latest development release with production dependencies type:

    ```
    (venv) # pip install -i https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple awscli-login
    ```

    If you need to test code that is checked out locally then type:

    ```
    (venv) # git clone -b feature/TEST_BRANCH https://github.com/YOUR_GIT_ID/awscli-login.git
    (venv) # cd awscli-login
    (venv) # pip install -e .
    ```
4. Enable plugin

    If this is your first time installing the plugin then enable it in your `~/.aws/config` file by typing:
    
    ```
    (venv) # aws configure set plugins.login awscli_login
    ```

3. Configure a test profile

   You should configure a fresh test profile for use with the following test plan

    ```
    (venv) # aws --profile test configure set region us-east-2
    ```

## Tests

- [ ] No Internet
      
      Disable your internet connection.
- [ ] Try bad urls for endpoint
- [ ] Deny keyring access
- [ ] Make ~/.aws-login unwritable and unreadable
- [ ] Try all properties and flags:

TESTED  ARG                           PROPERTY
PP      ecp-endpoint-url              +
PP      username                      +
PP      password                      +
PP      role-arn                      +
PP      -                             enable_keyring (--ask-password)
PP      factor                        +
        PP  auto
        PP  push
        PP  passcode
        FF  sms
        PP  phone
PP      passcode                      +
PP      refresh                       +
P-      verbose                       -
PP      ask-password                  ? (enable_keyring)
-P      -                             force-refresh
PP      duration                      +
PP      disable-refresh               +
PP      http_header_factor            +
PP      http_header_passcode          +