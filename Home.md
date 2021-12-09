### django shell
```
from blog.models import *
category = Category.objects.create(name="cat 1")
post = Post()
post.title = "post 1"
post.body = "body 1"
post.category = category
post.save()
tag1 = Tag.objects.create(name="tag 1")
tag2 = Tag.objects.create(name="tag 2")
post.tags.add(tag1)
post.tags.add(tag2)

>>> Post.objects.all()
<QuerySet [<Post: post 1>]>

>>> Category.objects.all()
<QuerySet [<Category: cat 1>]>

>>> Tag.objects.all()
<QuerySet [<Tag: tag 1>, <Tag: tag 2>]>


>>> post
<Post: post 1>

>>> Category.objects.filter(name="cat 1")
<QuerySet [<Category: cat 1>]>

>>> Category.objects.filter(name="cat 1").first()
<Category: cat 1>

>>> category = Category.objects.filter(name="cat 1").first()
>>> category
<Category: cat 1>

>>> post
<Post: post 1>

# ManyToMany 参照
>>> post.tags.all()
<QuerySet [<Tag: tag 1>, <Tag: tag 2>]>

# ManyToMany 逆参照
>>> tag1 = Tag.objects.filter(name="tag 1").first()
>>> tag1
<Tag: tag 1>
>>> tag1.post_set.all()
<QuerySet [<Post: post 1>]>

# ManyToMany 作成追加削除
create()
add()
remove()
clear()

>>> post
<Post: post 1>
>>> post.tags.all()
<QuerySet [<Tag: tag 1>, <Tag: tag 2>]>
>>> post.tags.clear()
>>> post.tags.all()
<QuerySet []>



>>> Tag.objects.all()
<QuerySet [<Tag: tag 1>, <Tag: tag 2>]>
>>> Tag.objects.filter(name="tag 1")
<QuerySet [<Tag: tag 1>]>
>>> Tag.objects.filter(name="tag 1").first()
<Tag: tag 1>
>>> tag1 = Tag.objects.filter(name="tag 1").first()
>>> tag1
<Tag: tag 1>
>>> tag2 = Tag.objects.filter(name="tag 2").first()
>>> tag2
<Tag: tag 2>

>>> post.tags.all()
<QuerySet []>
>>> post.tags.add(tag1)
>>> post.tags.add(tag2)
>>> post.tags.all()
<QuerySet [<Tag: tag 1>, <Tag: tag 2>]>



# ForeinKey　参照
>>> post.category
<Category: cat 1>

# ForeinKey 逆参照
>>> category
<Category: cat 1>
>>> category.post_set.all()
<QuerySet [<Post: post 1>]>

```