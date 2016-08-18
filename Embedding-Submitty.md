Sometimes, an instructor might wish to use Submitty as part of their course website without having students need to go to a separate Submitty url for submissions. This can be achieved easily through the use of an iFrame:

```
<iframe src="{$submitty_url}/index.php?course={$course}&semester{$semester}"></iframe>
```

Of course, we've found that going this approach raises the minor annoyance of refreshing the page (that contains the iFrame) generally takes you off the page you were viewing in the iFrame. This can be solved using some javascript (however, this does require that you are on the same domain for both the outer page and the iframe).

For this example we're assuming that you are using the Vagrant VM (and viewing a page served from the Vagrant VM) for the course `csci1000` in semester `f16`.

```
<script type="text/javascript">
document.addEventListener('DOMContentLoaded', function(){ 
    var url = localStorage.getItem("iframe_url");
    if (url != null) {
        document.getElementById("submitty").src = url;
}, false);

function saveUrl(url) {
    localStorage.setItem("iframe_url", url);
}
</script>
<iframe id="submitty" src="http://192.168.56.101/index.php?course=csci1000&semester=f16" onLoad="saveUrl('document.getElementById(\"submitty\").contentWindow.location.href');"></iframe>
```