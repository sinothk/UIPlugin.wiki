[来自：https://github.com/gjiazhe/WaveSideBar](https://github.com/gjiazhe/WaveSideBar)

## 1.来自：WaveSideBar
  
##2. xml
    <?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <android.support.v7.widget.RecyclerView
        android:id="@+id/rv_contacts"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

    <com.sinothk.ui.sideBar.WaveSideBar
        android:id="@+id/side_bar"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:paddingLeft="8dp"
        android:paddingRight="8dp"
        app:sidebar_text_color="#8D6E63" />
</RelativeLayout>

## 3.java

public class SideBarMainActivity extends AppCompatActivity {
    private RecyclerView rvContacts;
    private WaveSideBar sideBar;

    private ArrayList<Contact> contacts = new ArrayList<>();

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        initData();
        initView();
    }

    private void initView() {
        setContentView(R.layout.side_bar_activity_main);
        rvContacts = (RecyclerView) findViewById(R.id.rv_contacts);
        rvContacts.setLayoutManager(new LinearLayoutManager(this));
        rvContacts.setAdapter(new ContactsAdapter(contacts, R.layout.side_bar_item_contacts));

        sideBar = (WaveSideBar) findViewById(R.id.side_bar);
//        sideBar.setIndexItems("赵", "钱", "白", "孙", "李", "#");
//        sideBar.setPosition(WaveSideBar.POSITION_LEFT);
        sideBar.setOnSelectIndexItemListener(new WaveSideBar.OnSelectIndexItemListener() {
            @Override
            public void onSelectIndexItem(String index) {
                for (int i = 0; i < contacts.size(); i++) {
                    if (contacts.get(i).getIndex().equals(index)) {
                        ((LinearLayoutManager) rvContacts.getLayoutManager()).scrollToPositionWithOffset(i, 0);
                        return;
                    }else{
                    }
                }
            }
        });
    }

    private void initData() {
        contacts.addAll(Contact.getChineseContacts());
    }
}

##4.data  contacts.java中：

public static List<Contact> getChineseContacts() {
        List<Contact> contacts = new ArrayList<>();
        contacts.add(new Contact("B", "白虎"));
        contacts.add(new Contact("C", "常羲"));
        contacts.add(new Contact("C", "嫦娥"));
        contacts.add(new Contact("E", "二郎神"));
        contacts.add(new Contact("F", "伏羲"));
        contacts.add(new Contact("G", "观世音"));
        contacts.add(new Contact("J", "精卫"));
        contacts.add(new Contact("K", "夸父"));
        contacts.add(new Contact("N", "女娲"));
        contacts.add(new Contact("N", "哪吒"));
        contacts.add(new Contact("P", "盘古"));
        contacts.add(new Contact("Q", "青龙"));
        contacts.add(new Contact("R", "如来"));
        contacts.add(new Contact("S", "孙悟空"));
        contacts.add(new Contact("S", "沙僧"));
        contacts.add(new Contact("S", "顺风耳"));
        contacts.add(new Contact("T", "太白金星"));
        contacts.add(new Contact("T", "太上老君"));
        contacts.add(new Contact("X", "羲和"));
        contacts.add(new Contact("X", "玄武"));
        contacts.add(new Contact("Z", "猪八戒"));
        contacts.add(new Contact("Z", "朱雀"));
        contacts.add(new Contact("Z", "祝融"));
        contacts.add(new Contact("#", "121"));
        contacts.add(new Contact("#", "123"));

        return contacts;
    }

## 5. Adapter中

public class ContactsAdapter extends RecyclerView.Adapter<ContactsAdapter.ContactsViewHolder> {

    private List<Contact> contacts;
    private int layoutId;

    public ContactsAdapter(List<Contact> contacts, int layoutId) {
        this.contacts = contacts;
        this.layoutId = layoutId;
    }

    @Override
    public ContactsViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        LayoutInflater inflater = LayoutInflater.from(parent.getContext());
        View view = inflater.inflate(layoutId, null);
        return new ContactsViewHolder(view);
    }

    @Override
    public void onBindViewHolder(ContactsViewHolder holder, int position) {
        Contact contact = contacts.get(position);
        if (position == 0 || !contacts.get(position-1).getIndex().equals(contact.getIndex())) {
            holder.tvIndex.setVisibility(View.VISIBLE);
            holder.tvIndex.setText(contact.getIndex());
        } else {
            holder.tvIndex.setVisibility(View.GONE);
        }
        holder.tvName.setText(contact.getName());
    }

    @Override
    public int getItemCount() {
        return contacts.size();
    }

    class ContactsViewHolder extends RecyclerView.ViewHolder {
        public TextView tvIndex;
        public ImageView ivAvatar;
        public TextView tvName;

        public ContactsViewHolder(View itemView) {
            super(itemView);
            tvIndex = (TextView) itemView.findViewById(R.id.tv_index);
            ivAvatar = (ImageView) itemView.findViewById(R.id.iv_avatar);
            tvName = (TextView) itemView.findViewById(R.id.tv_name);
        }
    }
}

