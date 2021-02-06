# em-class

This is used within `<em-attributes>` to define default attributes for tags that specify a matching `class` attribute. For example:

```
<em-attributes>
   			
   <em-class name="heading" 
      font-size="24px" 
      line-height="140%" 
      color="#1f1f1f"
      css-class="heading" />

</em-attributes>
```

Here, if a tag specifies a `class="heading`, it will take on the attributes specified in the example `<em-class>` tag.


## Attributes
This can take any attribute that exists for other tags.