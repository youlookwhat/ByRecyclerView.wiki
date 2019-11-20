<!--<div align=center><img width="350" height=“150” src="https://raw.githubusercontent.com/youlookwhat/ByRecyclerView/master/art/png_logo_byrecyclerview.png"/></div>-->

## 1 概述
**ByRecyclerView**是一个用来处理App中列表展示的框架。它结合了`优化过的RecyclerView`和`多种BaseRecyclerViewAdapter`，最大的优点在于两者可以分开使用，**可自定义的刷新头部**、**可自定义的加载更多**、**不足第一屏上拉才加载更多**、**可结合SwipeRefreshLayout或其他刷新控件**等。

## 2 特性
- 1.支持 下拉刷新、加载更多
- 2.可随意切换 自带下拉刷新布局 / SwipeRefreshLayout
- 3.加载更多机制：手动上拉才执行加载更多
- 4.可设置自定义 下拉刷新布局 和 加载更多布局
- 5.添加/移除 HeaderView、FooterView
- 6.设置空布局 EmptyView
- 7.添加item的点击/长按事件
- 8.优化过的BaseAdapter (RecyclerView / ListView)，减少大量代码
- 9.Adapter结合DataBinding使用 (RecyclerView / ListView)
- 10.可添加万能分隔线（LinearLayout / GridLayout / StaggeredGridLayout）
- 11.默认使用AndoridX，且支持Support

## 3 主要类介绍
### 3.1 ByRecyclerView
 - addHeaderView/addFooterView
 - setEmptyView
 - 设置下拉刷新
 - 设置加载更多
### 3.2 Adapter
 - BaseByRecyclerViewAdapter - 万能适配器
 - BaseRecyclerAdapter - 单个item类型适配器

----待续