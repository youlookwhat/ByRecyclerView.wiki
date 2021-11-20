#### 1 [引入及极速设置][1]
 - 1.1 [引入][2]
 - 1.2 [极速设置][3]

#### 2 [ByRecyclerView][4]
 - 2.1 [使用自带下拉刷新][5]
 - 2.2 [使用加载更多][6]
 - 2.3 [添加item点击事件][7]
 - 2.4 [添加item长按事件][8]
 - 2.5 [addHeaderView][9]
 - 2.6 [addFooterView][10]
 - 2.7 [setStateView][11]
 - 2.8 [不满一屏不加载][12]
 - 2.9 [加载更多底部间距][13]
 - 2.10 [自定义下拉刷新][14]
 - 2.11 [自定义加载更多][15]
 - 2.12 [子View点击事件][16]
 - 2.13 [子View长按事件][17]
 - 2.14 [item 局部刷新][18]

#### 3 [Adapter][30]
 - 3.1 [单类型列表][31]
 - 3.2 [单类型列表(databinding)][32]
 - 3.3 [多类型列表实现][33]

#### 4 [ItemDecoration][40]
 - 4.1 [线性布局分割线][41]
 - 4.2 [宫格/瀑布流分割线][42]

#### 5 [设置StickyView][50]

#### 6 [设置Skeleton骨架图][60]
 - 6.1 [设置item骨架图][61]
 - 6.2 [设置view骨架图][62]

[1]:https://github.com/youlookwhat/ByRecyclerView/wiki#1-%E5%BC%95%E5%85%A5%E5%8F%8A%E6%9E%81%E9%80%9F%E8%AE%BE%E7%BD%AE
[2]:https://github.com/youlookwhat/ByRecyclerView/wiki#11-%E5%BC%95%E5%85%A5
[3]:https://github.com/youlookwhat/ByRecyclerView/wiki#12-%E6%9E%81%E9%80%9F%E8%AE%BE%E7%BD%AE

[4]:https://github.com/youlookwhat/ByRecyclerView/wiki#2-byrecyclerview
[5]:https://github.com/youlookwhat/ByRecyclerView/wiki#21-%E4%BD%BF%E7%94%A8%E8%87%AA%E5%B8%A6%E4%B8%8B%E6%8B%89%E5%88%B7%E6%96%B0
[6]:https://github.com/youlookwhat/ByRecyclerView/wiki#22-%E4%BD%BF%E7%94%A8%E5%8A%A0%E8%BD%BD%E6%9B%B4%E5%A4%9A
[7]:https://github.com/youlookwhat/ByRecyclerView/wiki#23-%E6%B7%BB%E5%8A%A0item%E7%82%B9%E5%87%BB%E4%BA%8B%E4%BB%B6
[8]:https://github.com/youlookwhat/ByRecyclerView/wiki#24-%E6%B7%BB%E5%8A%A0item%E9%95%BF%E6%8C%89%E4%BA%8B%E4%BB%B6
[9]:https://github.com/youlookwhat/ByRecyclerView/wiki#25-addheaderview%E5%A4%9Atype
[10]:https://github.com/youlookwhat/ByRecyclerView/wiki#26-addfooterview
[11]:https://github.com/youlookwhat/ByRecyclerView/wiki#27-setstateview%E7%A9%BA%E5%B8%83%E5%B1%80%E5%8A%A0%E8%BD%BD%E4%B8%AD%E5%B8%83%E5%B1%80%E9%94%99%E8%AF%AF%E5%B8%83%E5%B1%80
[12]:https://github.com/youlookwhat/ByRecyclerView/wiki#28-%E8%AE%BE%E7%BD%AE%E4%B8%8D%E6%BB%A1%E4%B8%80%E5%B1%8F%E4%B8%8D%E5%8A%A0%E8%BD%BD
[13]:https://github.com/youlookwhat/ByRecyclerView/wiki#29-%E8%AE%BE%E7%BD%AE%E5%8A%A0%E8%BD%BD%E6%9B%B4%E5%A4%9A%E5%B8%83%E5%B1%80%E5%BA%95%E9%83%A8%E9%97%B4%E8%B7%9D
[14]:https://github.com/youlookwhat/ByRecyclerView/wiki#210-%E8%87%AA%E5%AE%9A%E4%B9%89%E4%B8%8B%E6%8B%89%E5%88%B7%E6%96%B0%E5%B8%83%E5%B1%80
[15]:https://github.com/youlookwhat/ByRecyclerView/wiki#211-%E8%87%AA%E5%AE%9A%E4%B9%89%E5%8A%A0%E8%BD%BD%E6%9B%B4%E5%A4%9A%E5%B8%83%E5%B1%80
[16]:https://github.com/youlookwhat/ByRecyclerView/wiki#212-%E6%B7%BB%E5%8A%A0%E5%AD%90view%E7%9A%84%E7%82%B9%E5%87%BB%E4%BA%8B%E4%BB%B6
[17]:https://github.com/youlookwhat/ByRecyclerView/wiki#213-%E6%B7%BB%E5%8A%A0%E5%AD%90view%E7%9A%84%E9%95%BF%E6%8C%89%E4%BA%8B%E4%BB%B6
[18]:https://github.com/youlookwhat/ByRecyclerView/wiki#214-item-%E5%B1%80%E9%83%A8%E5%88%B7%E6%96%B0

[30]:https://github.com/youlookwhat/ByRecyclerView/wiki#3-adapter
[31]:https://github.com/youlookwhat/ByRecyclerView/wiki#31-%E5%8D%95%E7%B1%BB%E5%9E%8B%E5%88%97%E8%A1%A8%E6%9E%81%E7%AE%80%E5%AE%9E%E7%8E%B0
[32]:https://github.com/youlookwhat/ByRecyclerView/wiki#32-%E5%8D%95%E7%B1%BB%E5%9E%8B%E5%88%97%E8%A1%A8databinding
[33]:https://github.com/youlookwhat/ByRecyclerView/wiki#33-%E5%A4%9A%E7%B1%BB%E5%9E%8B%E5%88%97%E8%A1%A8%E5%AE%9E%E7%8E%B0

[40]:https://github.com/youlookwhat/ByRecyclerView/wiki#4-itemdecoration
[41]:https://github.com/youlookwhat/ByRecyclerView/wiki#41-%E7%BB%99linearlayout%E8%AE%BE%E7%BD%AE%E5%88%86%E5%89%B2%E7%BA%BF
[42]:https://github.com/youlookwhat/ByRecyclerView/wiki#42-%E7%BB%99%E5%AE%AB%E6%A0%BC%E7%80%91%E5%B8%83%E6%B5%81%E8%AE%BE%E7%BD%AE%E5%88%86%E5%89%B2%E7%BA%BF

[50]:https://github.com/youlookwhat/ByRecyclerView/wiki#5-%E8%AE%BE%E7%BD%AEstickyview

[60]:https://github.com/youlookwhat/ByRecyclerView/wiki#6-%E8%AE%BE%E7%BD%AEskeleton%E9%AA%A8%E6%9E%B6%E5%9B%BE
[61]:https://github.com/youlookwhat/ByRecyclerView/wiki#61-%E8%AE%BE%E7%BD%AEitem%E9%AA%A8%E6%9E%B6%E5%9B%BE
[62]:https://github.com/youlookwhat/ByRecyclerView/wiki#62-%E8%AE%BE%E7%BD%AEview%E9%AA%A8%E6%9E%B6%E5%9B%BE