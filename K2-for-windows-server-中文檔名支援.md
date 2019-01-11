administrator/components/com_k2/models/item.php

 ```php

require_once(JPATH_SITE.'/media/k2/assets/vendors/verot/class.upload.php/src/class.upload.php');
$handle = new Upload($file);

// Trigger K2 plugins
$dispatcher->trigger('onK2AfterDownload', array(&$attachment, &$params));

if ($application->isSite()) {
     $attachment->hit();
}
$len = filesize($file);
$filename = basename($file);

```

更改如下

 ```php

require_once(JPATH_SITE.'/media/k2/assets/vendors/verot/class.upload.php/src/class.upload.php');
$handle = new Upload($file);

// Trigger K2 plugins
$dispatcher->trigger('onK2AfterDownload', array(&$attachment, &$params));

if ($application->isSite()) {
     $attachment->hit();
}
$len = filesize($file);
// $filename = basename($file); <--
$fileinfo = explode('.',$attachment->filename);
$ext = end($fileinfo);
$filename = $attachment->title.".".$ext;


```