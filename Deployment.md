Deployment is solely done through [codeship](codeship.com/). User `codeship` owns the whole `/opt/katastr.io` directory, is a member of `nginx` group and `developers` group as well.

Note that each codeship project has unique public key that needs to be added to the `authorized_keys` file. Every project is deployed with the last commit hash appended.