Welcome to the Liferay Infinite Scroll for Asset Publisher Hook documentation!

Installation instructions :
-------------
1. Deploy plugin into Liferay instance
2. The plugin set up automaticaly during deploy process an ADT that load the first item as defined in asset publisher config 
3. You can modify the ADT to change HTML structure, but you should also modify the item template in configuration under "Infinite scroll" tab
4. To use variables into your item template you should define your metadata variables under the second tab of configuration menu

> **Variables that are injected implicitly :**

>* entryTitle
>* summary
>* viewURL


> **Explicit variables thar must be selected into metadata configuration menu** :
> 
>* createDate
>* modifiedDate
>* publishDate
>* priority
>* author
>* viewCount
>* categories
>* tags

***

Example :
-------------

```html
<li class="asset-item">
     <div class="asset-item-body">
           <strong>{entryTitle}</strong> <br>
           <small class="asset-item-date">{publishDate}</small>
           <div class="well asset-item-summary">{summary}</div>
           <div class="pull-right">
               <a class="btn btn-xs btn-white" href="{viewURL}"> {[Liferay.Language.get('read-more')]}<span class="hide-accessible">{[Liferay.Language.get('about')]} {entryTitle}</span> &raquo; </a>
          </div>
     </div>
</li>
```
