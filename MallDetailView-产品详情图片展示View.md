# 使用在商城产品详情页展示图片：

## xml中引入MallDetailView，基类为LinearLayout，所以有LinearLayout的所有属性

<ScrollView
        android:layout_width="match_parent"
        android:layout_height="match_parent">

        <com.sinothk.ui.mall.MallDetailView
            android:id="@+id/mallDetailView"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="vertical" />
    </ScrollView>
## JAVA 中调用：
        String[] urls = {
                "https://img.alicdn.com/imgextra/i4/113462038/TB2y0NFfMLD8KJjSszeXXaGRpXa_!!113462038.jpg",
                "https://img.alicdn.com/imgextra/i4/113462038/TB2rbXYfL6H8KJjSspmXXb2WXXa_!!113462038.jpg",
                "https://img.alicdn.com/imgextra/i4/113462038/TB2rbXYfL6H8KJjSspmXXb2WXXa_!!113462038.jpg",
                "https://img.alicdn.com/imgextra/i2/113462038/TB2NUXDfRDH8KJjSspnXXbNAVXa_!!113462038.jpg",
                "https://img.alicdn.com/imgextra/i2/113462038/TB2NUXDfRDH8KJjSspnXXbNAVXa_!!113462038.jpg",
                "https://img.alicdn.com/imgextra/i4/113462038/TB2rENDfRTH8KJjy0FiXXcRsXXa_!!113462038.jpg",
                "https://img.alicdn.com/imgextra/i2/113462038/TB2ZZNwfL2H8KJjy0FcXXaDlFXa_!!113462038.jpg",
                "https://img.alicdn.com/imgextra/i1/113462038/TB2rmRSfPnD8KJjSspbXXbbEXXa_!!113462038.jpg",
                "https://img.alicdn.com/imgextra/i2/113462038/TB2rupFfMLD8KJjSszeXXaGRpXa_!!113462038.jpg"

        };

        MallDetailView mallDetailView = (MallDetailView) this.findViewById(R.id.mallDetailView);
       // mallDetailView.setImgUrls(urls); // 参数是URL数组
        mallDetailView.setImgUrls(Arrays.asList(urls));// 参数是URL列表
        mallDetailView.setOnImgLongClickListener(new MallDetailView.OnImgLongClickListener() {
            @Override
            public void imgLongClick(int position, String imgUrl) {
                // position图片序号
                // imgUrl被长按图片的Url
            }
        });
![demo](https://github.com/sinothk/UIPlugin/blob/master/imgs/MallDetailView.png)

