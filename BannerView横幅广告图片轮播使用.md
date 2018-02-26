# 1. 引入UIPlugin：见Home Page

# 2. 
     <com.sinothk.ui.banner.BannerView
     android:id="@+id/banner"
     android:layout_width="match_parent"
     android:layout_height="200dp"
     android:background="#FFF" />
##
        BannerView banner = (BannerView) findViewById(R.id.banner);

        List<BannerBean> bannerBeanList = new ArrayList<>();
        BannerBean banner1 = new BannerBean("", "https://ss3.bdstatic.com/70cFv8Sh_Q1YnxGkpoWK1HF6hhy/it/u=2727129703,1839762678&fm=27&gp=0.jpg", 2);
        BannerBean banner2 = new BannerBean("T2", "https://ss3.bdstatic.com/70cFv8Sh_Q1YnxGkpoWK1HF6hhy/it/u=2160694151,724894006&fm=27&gp=0.jpg", 2);
        BannerBean banner3 = new BannerBean("T3", "https://ss2.bdstatic.com/70cFvnSh_Q1YnxGkpoWK1HF6hhy/it/u=1178098001,3025750323&fm=27&gp=0.jpg", 2);

        banner1.setIntent(new Intent(this, MallDemoMainActivity.class));
        banner2.setIntent(new Intent(this, SideBarMainActivity.class));

        bannerBeanList.add(banner1);
        bannerBeanList.add(banner2);
        bannerBeanList.add(banner3);

        BannerUtil.show(this, banner, bannerBeanList);

# 3. 启动/暂停

    @Override
    protected void onStart() {
        super.onStart();
        BannerUtil.startAutoPlay();
    }

    @Override
    protected void onStop() {
        super.onStop();
        BannerUtil.stopAutoPlay();
    }


参考：https://github.com/youth5201314/banner