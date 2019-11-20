<!--<div align=center><img width="350" height=“150” src="https://raw.githubusercontent.com/youlookwhat/ByRecyclerView/master/art/png_logo_byrecyclerview.png"/></div>-->

## 概述
**ByRecyclerView**是一个用来处理App中列表展示的框架。它结合了`优化过的RecyclerView`和`多种BaseRecyclerViewAdapter`，最大的优点在于**两者可以分开使用**，**可自定义刷新头部**、**可自定义加载更多**、**不足第一屏上拉才加载更多**、**可结合SwipeRefreshLayout或其他刷新控件**等。

## 特性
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

## 主要类介绍
### ByRecyclerView
 - addHeaderView/addFooterView
 - setEmptyView
 - 设置下拉刷新
 - 设置加载更多
### Adapter
 - BaseByRecyclerViewAdapter - 万能适配器
 - BaseRecyclerAdapter - 单个item类型适配器
 - BaseBindingAdapter  - 集合DataBinding的单个item类型适配器

## 1 引入及极速设置
### 1.1 引入
先在 build.gradle 的 repositories 添加
```
allprojects {
	repositories {
		...
		maven { url "https://jitpack.io" }
	}
}
```

然后在dependencies添加
```
dependencies {
	implementation 'com.github.youlookwhat:ByRecyclerView:1.0.8'         // 默认AndroidX版本
	implementation "com.github.youlookwhat:ByRecyclerView:1.0.8-support" // support版本引入
}
```
### 1.2 极速设置
 - 加入布局
```xml
<me.jingbin.library.ByRecyclerView
    android:id="@+id/recyclerView"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:layoutManager="LinearLayoutManager"
    tools:listitem="@layout/item_home" />
```

 - 使用BaseRecyclerAdapter
```java
public class OneTypeAdapter extends BaseRecyclerAdapter<DataItemBean> {

    public OneTypeAdapter(List<DataItemBean> data) {
        super(R.layout.item_main, data);
    }

    @Override
    protected void bindView(BaseByViewHolder<DataItemBean> holder, DataItemBean bean, int position) {
        holder.setText(R.id.view_bottom, bean.getTitle());
    }
}

mAdapter.setNewData(list);   // 设置第一页数据
```

 - 加载更多监听
```java
mRecyclerView.setOnLoadMoreListener(new ByRecyclerView.OnLoadMoreListener() {
    @Override
    public void onLoadMore() {
         mAdapter.addData(list);            // 设置及刷新数据
         mRecyclerView.loadMoreComplete();  // 加载更多完成 
         mRecyclerView.loadMoreEnd();       // 没有更多内容了
         mRecyclerView.loadMoreFail();      // 加载更多失败
    }
});
```

## 2 ByRecyclerView
> 集合下拉刷新、加载更多、添加/移除HeaderView或FooterView、设置EmptyView



----待续