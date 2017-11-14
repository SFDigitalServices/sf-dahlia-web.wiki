
- any new translation-update PRs gets merged to `multilingual` (unless ml gets merged, then it merges to `master` )
- co from `multilingual` pull it down run `git-sync-translations`
  - Do:

    git checkout multilingual
    git branch -D translations
    git checkout -b translations
    git push origin translations --force 

- it creates a new branch from `multilingual` (once `multilingual` gets merged, we'll be checking out from `master` ), and pushes it to translations branch
- Then run: takes what's on `translations` branch and pushes it to POEdit

     `curl ` [`https://poeditor.com/api/webhooks/github?api_token=925b1c73349548271f2f228f8a7b3ce1&id_project=57183&language=en&operation=sync_terms_and_translations`](https://poeditor.com/api/webhooks/github?api_token=925b1c73349548271f2f228f8a7b3ce1&id_project=57183&language=en&operation=sync_terms_and_translations) 

- it will delete terms no long on `locale-en.json` , it will remove from other languages as it's the mother json
- When you ADD new content, go to POEdit and add the tags related to the terms - `short form`
- Then run: commit latest translations from POE -> Github (translations branch) for all 4 languages

      # commit latest translations from POE -> Github (translations branch) for all 4 languages
      # - an individual commit will be made on the translations branch per curl / language
      curl https://poeditor.com/api/webhooks/github?api_token=925b1c73349548271f2f228f8a7b3ce1&id_project=57183&language=en&operation=export_terms_and_translations
      curl https://poeditor.com/api/webhooks/github?api_token=925b1c73349548271f2f228f8a7b3ce1&id_project=57183&language=es-419&operation=export_terms_and_translations
      curl https://poeditor.com/api/webhooks/github?api_token=925b1c73349548271f2f228f8a7b3ce1&id_project=57183&language=tl&operation=export_terms_and_translations
      curl https://poeditor.com/api/webhooks/github?api_token=925b1c73349548271f2f228f8a7b3ce1&id_project=57183&language=zh-TW&operation=export_terms_and_translations

- Then run:

    # re-sort the file and push again
    git pull origin translations
    grunt translations
    git commit app/assets/json/translations/* -m '[translations] sorted translations after POEditor merge'
    git push origin translations
    
    # start the process of opening the PR; view the diff
    open https://github.com/Exygy/sf-dahlia-web/compare/multilingual...translations?expand=1

- this will create a PR merge from `translations` to `multilingual` branch
- Open up [`dahlia-qa-translations.herokuapp.com`](http://dahlia-qa-translations.herokuapp.com) and share with Barry

 **FLAGS** :

- if there's any change diff in English, it may be an issue, if someone on PO-Edit changed an already established english translation
- In this case, we need to see when it was updated and when we created it, and if so, we update PO-edit with the correct content and notice that the diff isn't on the PR anymore
- with the new PO-Edit so we don't overwrite their changes and mark the foreign language translations as `fuzzy`

 **TO-DO:** 

- PROPOSE NOT ALLOW EDIT ENGLISH STRINGS ON POEDIT INSTEAD
- When updating EXISITING STRINGS, AND MARK THOSE AS FUZZY ON FOREIGN LANGUAGE TRANSLATIONS ON PO-EDIT, AND WHEN THEY'RE DONE, TO UNFUZZY THEM.
- Coordinate with Barry on how to sync up on foreign language translations