## Updating Django translations

```
cd finder && python ../manage.py makemessages -l fr && cd ..
./manage.py makemessages -l fr

# To see what new translations were added.
git diff
```

Edit the new translations in `finder/locale/fr/LC_MESSAGES/django.po`. Change the new translations' `msgstr` and remove any lines like:

```python
#, fuzzy
#| msgid "Existing close match"
```

```
cd finder && python ../manage.py compilemessages && cd ..
./manage.py compilemessages
```
