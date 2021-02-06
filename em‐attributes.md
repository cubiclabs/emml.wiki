# em‐attributes

This is used within `<em-head>` to define default attributes for tags and to define reusable attribute classes that can be applied to tags. For example:

```
<em-attributes>
   <em-row background-color="white" padding="0 5%" />

   <em-text 
      color="#444444" 
      font-family="arial" 
      font-size="16px" 
      line-height="150%"
      padding="10px 0" />
			
   <em-class name="heading" 
      font-size="24px" 
      line-height="140%" 
      color="#1f1f1f"
      css-class="heading" />

</em-attributes>
```

From the example above, all `<em-row>` tags will all be assigned a white background and 5% left and right padding values. All `<em-text>` tags will have the colour, font and padding values specified here.

If a tag can specifies a `class="heading`, it will take on the attributes specified in the example '<em-class>' tag.


## Attributes
This tag does not have any attributes of its own.