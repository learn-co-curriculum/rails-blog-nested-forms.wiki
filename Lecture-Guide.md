##Step 1
Ok so we have a way to make a new post. Since we need a way to tag our post, our form is going to need an input for us to do that. Let's start there.

```ruby
 <div class="field">
    <%= f.collection_check_boxes :tag_ids, Tag.all, :id, :name %><br>
      <%= f.fields_for(:tags, Tag.new) do |tag_form| %>
      <p>Add a new tag:</p><br>
      <%= tag_form.label :name %>
      <%= tag_form.text_field :name %>
    <% end %>
  </div>
```
###Break Down
  
`<%= f.collection_check_boxes :tag_ids, Tag.all, :id, :name %>`

1. What is `f` giving us access to?
2. If we inspect `:tag_ids` in our browser, what will it look like?
3. Why do we need to include `Tag.all`?
4. What are we using `:id` for?
5. What is `:name` for?

**The first argument passed to `collection_check_boxes` always needs to be the _attribute of the parent object_ (in this case the `@post`) that our nested form is dealing with.** Each object in the collection will get it's own checkbox.

`:tag_ids` will be the key in params. You check the checkbox, the tag ids get sorted into an array, which goes into params with a key of `:tag_ids`.

_Question: Why do we have to write specifically `:tag_ids`? What is it about our `Post` model that makes us want to name it like that? Explain that we are building our form structure to play nicely with our `Post` model!_

`Tag.all` This represents our collection of tags. **The second argument passed to `collection_check_boxes` always needs to be a collection.** Each object in the collection will get it's own checkbox.

**The third argument passed to `collection_check_boxes` is the _attribute_ whose _value_ we want to "collect".**

`:id` This is the `id` of the tag, that when checked, will be passed into your params.

**The fourth argument passed to `collection_check_boxes` is the _attribute_ whose _value_ we want to use as a label for each checkbox.**

`:name` This is the label for each tag. It is the text that shows up next to each tag in your browser.

###Break Down

```ruby
 <%= f.fields_for(:tags, Tag.new) do |tag_form| %>
   <p>Add a new tag:</p><br>
   <%= tag_form.label :name %>
   <%= tag_form.text_field :name %>
 <% end %>
```
1. What does `fields_for` do for us?
2. `(:tags, Tag.new)` => What does this do?

_Questions: what does each argument passed to `fields_for` represent? What is `tag_form`? What is the html that this will generate? (Inspect the form and show how Rails makes it all nicely nested.)_

Let's go ahead and submit a post with a new tag. What happened? 
It will create the post, but why didn't our tag get saved?

###We need
`accepts_nested_attributes_for :tags` in our `Post` model

`:tags_attributes => [:id, :name]` in our `PostsController`

**After using `accepts_nested_attributes_for`, talk about what method this macro provides for you. Then delete it and build a custom `tags_attributes=` method.** 

###Tips
- Go over the importance of binding into your `create` action in the `PostsController` and checking `params`