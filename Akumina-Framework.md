Akumina Framework

Example HTML View
```HTML

<div class="entry">
  <h1>{{title}}</h1>
  <div class="body">
    {{body}}
  </div>
</div>
```

UI Model
```Javascript
{ 
  title: "My New Post", 
  body: "This is my first post!"
}
```

Final Output
```HTML
<div class="entry">
  <h1>My New Post</h1>
  <div class="body">
    This is my first post!
  </div>
</div>
```

