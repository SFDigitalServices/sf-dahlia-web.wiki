

# PO-Edit / Translations

Any new translation-update pull requests gets merged to `multilingual`. This will change when `multilingual` is released, which then translation PRs gets merged to `master` 

> These commands can be found on `git-sync-translations` file on the `multilingual` branch.

### Step 1: Create and push new translations branch
Run the following commands:
```
git checkout multilingual
git pull origin multilingual
git branch -D translations
git checkout -b translations
git push origin translations --force 
```
This creates a new branch from `multilingual`  and pushes it to translations branch
	
### Step 2: Update new `master` content updates on PO-Edit
 Check any new updates to existing strings in `locale-en.json` vs. master. (E.g. if there is a content update feature that has been merged to master, and make sure that content has been updated in POEditor.)

### Step 3: Sync translations *to* PO-Edit
Run: 
```
curl https://poeditor.com/api/webhooks/github?api_token=925b1c73349548271f2f228f8a7b3ce1&id_project=57183&language=en&operation=sync_terms_and_translations
```

This adds any new terms from `locale-en.json` to POEdit. It will also delete English and non-English terms on POEdit that are no longer on `locale-en.json` . This command preserves the updates any content editors may have made.

### Step 4:  Add relevant tags on POEdit if necessary
If there is new content from `local-en.json`, go to POEdit and add the tag related to the terms - e.g. `short-form`, so that translators know where to find them. For example, they are currently being told to just look for `short-form` terms to translate (as of 11/15/17).

### Step 5: Sync POEdit translations *to* translations branch 
 Commit latest translations from POE -> Github (translations branch) for all 4 languages

```
curl https://poeditor.com/api/webhooks/github?api_token=925b1c73349548271f2f228f8a7b3ce1&id_project=57183&language=en&operation=export_terms_and_translations

curl https://poeditor.com/api/webhooks/github?api_token=925b1c73349548271f2f228f8a7b3ce1&id_project=57183&language=es-419&operation=export_terms_and_translations

curl https://poeditor.com/api/webhooks/github?api_token=925b1c73349548271f2f228f8a7b3ce1&id_project=57183&language=tl&operation=export_terms_and_translations

curl https://poeditor.com/api/webhooks/github?api_token=925b1c73349548271f2f228f8a7b3ce1&id_project=57183&language=zh-TW&operation=export_terms_and_translations
```

  An individual commit will be made on the translations branch per curl / language

### Step 6: Re-sort the translations file and push again
Run
```
git pull origin translations
grunt translations
git commit app/assets/json/translations/* -m '[translations] sorted translations after POEditor merge'
git push origin translations

``` 

### Step 7: Create the Pull Request and send client the app for review

Run:
```
# start the process of opening the PR; view the diff
open https://github.com/Exygy/sf-dahlia-web/compare/multilingual...translations?expand=1
```

This will create a PR merge from `translations` to `multilingual` branch. Check for flags.

 **FLAGS** :

 - If there's any diffs in English, check if someone on PO-Edit changed an already established English translation.
   - If so, we need to see when it was updated and when we created our translation, and update PO-edit with the correct content and **re-run the syncing outlined above** . Doing this will result in the diff not being on the PR anymore
 - If there are content updates to already established terms,  we mark the foreign language translations as `fuzzy` so we don't overwrite their changes

### Step 8: Share Translations Review App with City
Open up [`dahlia-qa-translations.herokuapp.com`](http://dahlia-qa-translations.herokuapp.com) and share with Barry


## Next steps:

 **TO-DO:** 
1. Propose to the city that if they want to update the content of existing strings, to create a story instead. This way the engineering team doesn't have to retroactively trace content updates on POEdit.
2. Coordinate with Barry on how to sync up on foreign language translations. E.g. marking foreign language translations as fuzzy, and when the translator is done, mark them as unfuzzy.