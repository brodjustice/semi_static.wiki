If you have defined a subscriber model in you app and set it in `config/initializers/semi_static.rb`, for example like this:
```
    config.subscribers_model = {'User' => 'new_user_session_path'}
```
then you will typically have a method to test for the subscriber sign in. In the above case when using the devise gem it will be `current_user!`. SemiStatic will now allow you to have protected downloads via the SemiStatic::Squeeze.
Create a new Squeeze in the admin console and remember it's ID. You will not need to fill in all the fields, perhaps just the title and you will of course need to provide the document that you wish to restrict.
You can now link to a SemiStatic protected route to that document, it will be of the form:
```
http://mywebsite.com/documents/restricted/[Squeeze ID]
```
The document will only be sent to the browser if your subscriber model returns none-nil to, in our example, `current_user!`