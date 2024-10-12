查看文章时的一键到顶部。比较简陋.jpg

有三种效果：

- 鼠标不在范围的`mouse_out_ani`
- 鼠标悬浮的`mouse_hover_ani`
- 鼠标点击的`mouse_click_ani`

在`themes/2top`目录下放入你喜欢的图片

修改`themes/milk/_config.yml`：

```yaml
# scroll to top
scroll2top:
  mouse_out_ani: ['/2top/out_1.png']
  mouse_hover_ani: ['/2top/hover_1.png', '/2top/hover_2.png']
  mouse_click_ani: ['/2top/click_1.png', '/2top/click_2.png', '/2top/click_3.png']
```