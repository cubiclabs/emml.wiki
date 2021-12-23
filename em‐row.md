# em-row

This will expect one or more `<em-column>` as child elements as it contains a 'ghost table' row for Outlook rendering. 

```
<em-row>

   <em-column>
      Column A
   </em-column>

   <em-column>
      Column B
   </em-column>

</em-row>
```


## Attributes

| Attribute | Default | Notes |
| :-------- | :------ | :---- |
| align |  |  |
| background-color |  |  |
| background-position | top center |  |
| background-repeat | repeat |  |
| background-size | auto |  |
| background-url |  |  |
| border |  |  |
| border-bottom |  |  |
| border-left |  |  |
| border-radius |  |  |
| border-right |  |  |
| border-top |  |  |
| css-class |  |  |
| direction | ltr |  |
| full-width |  |  |
| height |  |  |
| outlook-bg-height |  |  |
| outlook-bg-url |  |  |
| outlook-bg-width |  |  |
| outlook-hidden |  | Set to `outlook-hidden="outlook-hidden"` in order to hide from Outlook |
| outlook-nobgimage | false |  |
| padding | 20px 0 |  |
| padding-bottom |  |  |
| padding-left |  |  |
| padding-right |  |  |
| padding-top |  |  |
| section | false | If true, the Outlook 'ghost table' is not inserted, effectively turning this into a `<em-section>` tag where elements other than `<em-column>` can be used |
| template |  |  |
| text-align | left |  |
| valign | top |  |