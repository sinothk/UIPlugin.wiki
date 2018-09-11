来自：https://github.com/KingJA/SwitchButton

# 1.xml

  <resources>
    <array name="switch_tabs">
        <item>点个Star</item>
        <item>狠心拒绝</item>
        <item>狠心item</item>
    </array>
  </resources>

## 布局：

        <com.sinothk.ui.tab.switchTab.lv1.SwitchMultiButton
        android:id="@+id/switchmultibutton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="10dp"
        android:padding="8dp"
        app:smb_selectedColor="#077000"
        app:smb_selectedTab="0"
        app:smb_strokeRadius="5dp"
        app:smb_strokeWidth="1dp"
        app:smb_switchTabs="@array/switch_tabs"
        app:smb_textSize="14sp"
        app:smb_typeface="DeVinneTxtBT.ttf" />

        <com.sinothk.ui.tab.switchTab.lv1.SwitchMultiButton
        android:id="@+id/switchmultibutton2"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="10dp"
        android:padding="8dp"
        app:smb_selectedColor="#F77000"
        app:smb_selectedTab="0"
        app:smb_strokeRadius="5dp"
        app:smb_strokeWidth="1dp"
        app:smb_switchTabs="@array/switch_tabs"
        app:smb_textSize="14sp"
        app:smb_typeface="DeVinneTxtBT.ttf" />

# 2. java

        //set switch tabs with ***app:switchTabs*** in xml
        SwitchMultiButton switchmultibutton = (SwitchMultiButton) findViewById(R.id.switchmultibutton);
        switchmultibutton.setOnSwitchListener(new SwitchMultiButton.OnSwitchListener() {
            @Override
            public void onSwitch(int position, String tabText) {
                Toast.makeText(SwitchTabDemoActivity.this, tabText, Toast.LENGTH_SHORT).show();
            }
        });

        //or set switch tabs in java code
        SwitchMultiButton mSwitchMultiButton2 = (SwitchMultiButton) findViewById(R.id.switchmultibutton2);
        mSwitchMultiButton2.setText("点个Star", "狠心拒绝").setOnSwitchListener(new 
        SwitchMultiButton.OnSwitchListener() {
            @Override
            public void onSwitch(int position, String tabText) {
                Toast.makeText(SwitchTabDemoActivity.this, tabText, Toast.LENGTH_SHORT).show();
            }
        });

        mSwitchMultiButton2.setSelectedTab(0);

![图片](https://github.com/sinothk/UIPlugin/blob/master/imgs/SwitchTabDemoActivity.png?raw=true)