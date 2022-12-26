You should be signed in with the account you wish to use with avail before following the steps below.

### Create a project

1. Head to [https://console.cloud.google.com/projectcreate](https://console.cloud.google.com/projectcreate) or select "New project" in the project dropdown on the [Google Cloud Console homepage](https://console.cloud.google.com).

<img src="https://user-images.githubusercontent.com/19630228/209515079-22f16521-8057-4399-8e07-991c26569df3.png" width="400" height="auto">

2. Set the name of the project to "avail" and click the create button.

<img src="https://user-images.githubusercontent.com/19630228/209514673-e2d2cf3e-805d-45fc-bfa6-0769f10c1b16.png" width="400" height="auto">

### Setup OAuth

1. Select your newly created project in the project dropdown.

2. Search for "OAuth consent screen" in the search bar.

3. Select "External" and click create.

<img src="https://user-images.githubusercontent.com/19630228/209515375-850f5349-76af-4b1d-9e10-89e874efcf60.png" width="500" height="auto">

4. Fill out the required fields of the form: App name, User support email, Developer contact information

5. On the "Scopes" screen, click "Add or remove scopes".

<img src="https://user-images.githubusercontent.com/19630228/209516500-5a2faec1-70d9-41ac-8a97-a18004635115.png" width="600" height="auto">

6. Enter `https://www.googleapis.com/auth/calendar` into the "Manually add scopes" text box and click "Add to table".

<img src="https://user-images.githubusercontent.com/19630228/209517214-257cf1f5-ff27-4929-8977-61635c2d44d2.png" width="600" height="auto">

7. Click "Update".

8. Click "Save and continue".

9. If you wish to connect more Google accounts to avail, you can add them as test users.

<img src="https://user-images.githubusercontent.com/19630228/209517967-6f26b4c4-3ec6-48ba-8c85-52fa59df2fc0.png" width="600" height="auto">

### Retrieve OAuth credentials

1. Click on "Credentials" in the left sidebar.

<img src="https://user-images.githubusercontent.com/19630228/209518150-cf0ecd1a-bdab-4af3-9fce-d071804d0026.png" width="400" height="auto">

2. Click on "Create credentials".

<img src="https://user-images.githubusercontent.com/19630228/209518375-4e9287a1-5d54-4258-8ea2-4801c04f98cc.png" width="500" height="auto">

3. Select "OAuth client ID".

4. Select "Desktop app" in the application type dropdown and click "Create".

5. A popup containing your client ID and client secret will appear. You will need to provide both to avail.

<img src="https://user-images.githubusercontent.com/19630228/209519412-c3333593-282c-42af-a6c3-93e0a4b46846.png" width="500" height="auto">

### `avail` config

Create/update the file at `$HOME/.avail/conf.toml` to have your credentials:

```toml
[google]
client_id = '<client_id>'
client_secret = '<client_secret>'
```