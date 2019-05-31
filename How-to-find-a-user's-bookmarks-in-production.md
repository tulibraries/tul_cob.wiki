1. `cd /var/www/tul_cob`
2. `RAILS_ENV=production bundle exec rails c`
3. `User.where(uid: "temple id")`
4. `Bookmark.where(user_id: "number from search above")

You should now see a list of the users bookmarks. To get a list of ids:

`Bookmark.where(user_id: "number from search above").map(&:document_id).each { |id| puts id }` 

