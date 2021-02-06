# em-preview

This is used within the `<em-head>` to define hidden preview text. This does not appear in the rendered output, but some email clients will display this immediately after the email subject.

```
<em-eml>

   <em-head>

      <em-preview>This is my preview text</em-preview>

   </em-head>

</em-eml>
```

## Attributes

em-preview
| Attribute | Default | Notes |
| :-------- | :------ | :---- |
| previewpadding | true | Pads after the preview text with `&nbsp;&zwnj;` to push the actual email content away from any preview text that gets used in email clients |