# Playwright Check

## Playwright Check

Playwright is a type of browser check that works similar to the [browser check](https://docs.apica.io/platform-docs/synthetic-monitoring-overview/explore-the-platform/check-types/browser-check) type however, to use playwright you will need to create and upload your typescript or python script to a repository such as GitHub, GitLab, Bitbucket, Azure DevOps and HTTP.

If the following requirements are not met the check runner will not recognize it as a valid file and you will not get a successful result:

##### **Typescript:**

·      If your script is made in typescript the filename needs to end in `.spec.ts`

·      You need to import certain commands in the beginning of the test like this: `import { test, expect } from '@playwright/test';`

##### **Python:**

·      If it’s made in python it needs to start with `test_` and end in `.py`

·      You need to import certain commands in the beginning of the test like this:

```
import os
import re

from playwright.sync_api import Page, expect
```

&#x20;

### How to set up a Playwright check

Only steps 1-3 are required to create the check.

1\.        Add a name

2\.        Select an existing repository from the dropdown or create a new a new one by clicking on + Add

3\.        Add the filepath eg. `scriptfolder/myscript.spec.ts` or `myscript.py`

4\.        Add any additional settings that you need

5\.        Save and run the check

6\.        Verify that it works

&#x20;

### Script examples

We have some example scripts [here](https://github.com/ApicaSystem/apica-sample-playwright-scripts) that you can have a look at to get a feel of what is required for a working script, this includes both typescript and python.

&#x20;

### Encrypt secrets

{% hint style="warning" %}
To use encrypted secrets the test needs to be made in typescript!
{% endhint %}

·      By following the steps below the secrets will be stored in an encrypted file in your repository, once the file has been encrypted you will not be able to read it in plain text again.

·      Your script will not contain any secrets

·      The decrypted copy only exists during the check run and will be deleted afterwards

·      Encrypted values such as passwords are shown as `*****` in the check results

·      It uses the free, open-source [cryptify](https://www.npmjs.com/package/cryptify) tool, so nothing from Apica is needed to encrypt files

&#x20;

##### Limits:

·      Only password fields are masked automatically, if secrets are sent to other fields such as username or the console it will be visible in plain text

·      The application address is not hidden in the results even if it’s in the encrypted file

·      Anyone that can edit the check can change the decrypt key

·      Only the environment file in decrypted, other files are read as they are

#### &#x20;

To encrypt and run your file you will need the following:

·      A repository

·      Node.js 18 or later (needed for cryptify)

·      A check location that can access your application (public or private)

&#x20;

How to encrypt the secrets:

1\.        Create a file that ends with `.config.ts`, eg. `secrets.config.ts`

2\.        Copy and paste the following:

```
import {defineConfig} from "@playwright/test";
 
process.env.APP_USERNAME = "their-username";
process.env.APP_PASSWORD = "their-password";
 
export default defineConfig({
    testDir: ".",
    testMatch: "myscript.spec.ts",
    use: {baseURL: "https://their-app.example.com"}
});
```

3\.        Add, remove and change any variable names that you need, change the username and password, change the test name to match your own and change or remove the URL

4\.        Save the file and create a backup (with or without the secrets), after encrypting the file you will not be able to read it in plain text and will not be able to make any changes

5\.        Encrypt your file with: `npx cryptify encrypt secrets.config.ts -p '<your key>'`\
Save the key in a secure place such as a password manager (Apica can’t recover a lost key)

6\.        Commit the test and encrypted secrets file in the same folder in your repository, do NOT include the backup (plain text) secrets file!

7\.        In your check settings add the test file as usual: `scriptfolder/myscript.spec.ts`\
Then add your secrets file in the environment file field: `scriptfolder/secrets.config.ts`\
Add the key from step 5 in the decrypt key field

8\.        Save and run the check

9\.        Verify that the secrets are masked in the results

&#x20;

### Mask secrets

Your secrets will not be encrypted, they will still be visible in plain text in the check settings!

If you’re using python instead of typescript you will not be able to encrypt your secrets but you can still mask them in the check results which can be done with the following:

1\.        Create environment variables inside your script, here’s an example:

```
    username = os.environ.get("DEMO_USERNAME")
    password = os.environ.get("DEMO_PASSWORD")
    assert username, "DEMO_USERNAME should be set in the check's Environment Variables"
    assert password, "DEMO_PASSWORD should be set in the check's Environment Variables"
 
    page.goto(f"{BASE_URL}/login")
    page.click("button.auth-email-button")
    page.get_by_test_id("login-username").fill(username)
    page.get_by_test_id("login-password").fill(password)
    page.click("button[type=submit]")
```

2\.        Save your script and commit it to your repository

3\.        In your check settings add all the usual settings that you need and your environment variables in the Environment Variables field like this:\
`DEMO_USERNAME=user@company.com,DEMO_PASSWORD=SecretPassw0rd!`

4\.        Save and run the check

5\.        Verify that the secrets are masked in the result
