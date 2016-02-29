First, check out the [original repository](https://github.com/scdoshi/jquery-ajaxchimp). There you can find a relatively simple guide on how to make the whole thing work.

Then you can also follow my guide to customise the form and give it a better look. As you choose the embedded form in your list category it will have some code you will need to remove:
- The line that says `<link href="//cdn-images.mailchimp.com/embedcode/slim-*.css" rel="stylesheet" type="text/css">`
- The inline styles `<style type="text/css">...</style>`
- Optionally, you can remove the label `<label for="mce-EMAIL">Subscribe to our mailing list</label>`

Then, you will have to add the following classes:
- `center` to the `div#mce-EMAIL`
- `btn btn-large btn-flat waves-effect waves-light` to `input#mc-embedded-subscribe`

That's it, you should now have a working and styled subscription form.