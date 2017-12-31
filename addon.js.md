# addon.js
In XenForo 1, all of an addon's data was contained in a `.xml` file. In XenForo 2, this data has been split up. Various types of add-on data (such as phrases, templates, etc.) are stored in the addon's directory however the addon's title, version, developer information (essentially all the information describing the addon) have been split into an `addon.json` file.

## Creation
This file is created in two ways:
1. Manually - by you, in which case it must contain the following minimum information:
```json
{
    "title": "My addon by me",
    "version_id": 10000000,
    "version_string": "1.0.0 Alpha"
}
```
2. Using the XenForo CLI
```bash
php cmd.php xf-addon:create <addon_name>
``` 

## Example
```json
{
    "legacy_addon_id": "XenGallery",
    "title": "XenForo Media Gallery",
    "description": "The XenForo Media Gallery is an add-on that allows you and your users to create galleries of images and videos in your forum, organized into admin-defined categories or user-created albums.",
    "version_string": "2.0.0 Alpha",
    "version_id": 902000010,
    "dev": "XenForo Ltd.",
    "dev_url": "https://xenforo.com/",
    "faq_url": "https://xenforo.com/help/media-gallery/",
    "support_url": "https://xenforo.com/community/forums/media-gallery-support.87/",
    "extra_urls": {},
    "require": {
        "XF": [2000010, "XenForo 2.0.0+"],
        "php": ["5.4.0", "PHP 5.4.0+"]
    },
    "icon": "icon.png"
}
```
Source: [XenForo Forum - XenForo 2.0 Development Updates](https://xenforo.com/community/threads/xenforo-2-0-development-updates-from-xf2demo.139565/)

## Properties
I'm going to try my best here. I've scraped together as much documentation as I could be bothered to find.  
Let me know if I've missed something

<table>
<thead>
<th>Property</th>
<th>Description</th>
</thead>
<tbody>
<tr>
<td><code>legacy_addon_id</code></td>
<td>Used to enable automatic handling of addon ID changes when upgrading from XenForo 1 to XenForo 2.</td>
</tr>

<tr>
<td><code>title</code></td>
<td>The title of the addon. This will show in the AdminCP.</td>
</tr>

<tr>
<td><code>description</code></td>
<td>A description of the addon. This will show in the AdminCP.</td>
</tr>

<tr>
<td><code>version_string</code></td>
<td>The human-readable addon version. This will show in the AdminCP.</td>
</tr>

<tr>
<td><code>version_id</code></td>
<td>The internal ID used by XenForo to track updates to your addon. This must be incremented every release.</td>
</tr>

<tr>
<td><code>dev</code></td>
<td>The name of the developer of the addon. This will show in the AdminCP.</td>
</tr>

<tr>
<td><code>dev_url</code></td>
<td>If set, the developer's name will show in the AdminCP as a hyperlink, with this as the target (href).</td>
</tr>

<tr>
<td><code>faq_url</code></td>
<td>If set, an FAQ hyperlink will show in the AdminCP, with this as the target (href).</td>
</tr>

<tr>
<td><code>support_url</code></td>
<td>If set, a support hyperlink will show in the AdminCP, with this as the target (href).</td>
</tr>

<tr>
<td><code>extra_urls</code></td>
<td>An array of properties, the key being the link text and the value being the link target (href).<br>&quot;<i>[These] allow you to display links to other relevant things related to the add-on (perhaps a bug reports link, a manual or whatever you like).</i>&quot;</td>
</tr>

<tr>
<td><code>require</code></td>
<td>A set of requirements that need to be met for XenForo to allow installation of the addon. See <a href="#requirements">Requirements</a> for more information.</td>
</tr>

<tr>
<td><code>icon</code></td>
<td>The icon of the resource. This can be a Font Awesome icon name (e.g. <code>fa-shopping-bag</code>, or the path to an image file.)</td>
</tr>

</tbody>
</table>

## Requirements
"_The require array is a standard way of blocking an add-on install or upgrade if the environment doesn't support the required dependencies.  
It's also possible to require other add-ons to be installed first, and also block install if certain PHP extensions are missing or not enabled._"

As you can see in the example, the key specifies the requirement (be it <code>XF</code> for XenForo, <code>php</code> for PHP, presumably an addon ID for an addon, and again - making an assumption here, the name of the PHP extension for the PHP extension.)
The value specifies (in the first argument) the ID or version code and (in the second argument) what seems to be the human readable name for this requirement - likely, for use in error messages.

## Source(s)
* [XenForo Forum - XenForo 2.0 Development Updates](https://xenforo.com/community/threads/xenforo-2-0-development-updates-from-xf2demo.139565/)
* [addon.json - XenForo 2.0 - Developer Documentation](https://xenforo.com/xf2-docs/dev/add-on-structure/#addonjson-file)