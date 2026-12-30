# AppLaunchFlow screenshots on Codemagic

Copy export.mjs and codemagic.yaml into the repository root, or merge the workflow into your existing file. Add an environment group named applaunchflow in Codemagic with ALF_PROJECT_ID and a secret ALF_API_KEY scoped to that project with read and create exports access. See the [API guide](https://dashboard.applaunchflow.com/docs/api).

Set ALF_LANGUAGES to languages saved in your project and select [store sizes](https://www.applaunchflow.com/app-store-screenshot-sizes) with ALF_FORMATS. For multiple screenshot sets, specify ALF_VARIANT_ID. Run the workflow and inspect the manifest and PNG artifacts. Fastlane deliver takes store-screenshots/fastlane/screenshots and supply takes store-screenshots/fastlane/metadata/android. This workflow never publishes to a store. Use a clean checkout and restrict secret access to trusted branches.

The verify-export workflow uses only local sample data. Run it before adding any secrets.
