RecyclerView不像ListView一样可以直接通过设置addHeaderView和addFooterView添加头布局和脚布局，但是RecyclerView更加灵活，
用一个通用的Adapter，可以直接通过像LIstView那样添加头布局和脚布局。
        DataAdapter dataAdapter = new DataAdapter(this, titles);
        HeaderAndFooterAdapter mHeaderAndFooterAdapter = new HeaderAndFooterAdapter(dataAdapter);
        TextView textView = new TextView(this);
        textView.setText("head1");
        TextView textView3 = new TextView(this);
        textView3.setText("head3");
        TextView textView1 = new TextView(this);
        textView1.setText("footer1");
        mHeaderAndFooterAdapter.addHeaderView(textView);
        mHeaderAndFooterAdapter.addHeaderView(textView3);
        mHeaderAndFooterAdapter.addFooterView(textView1);
        recyclerView.setAdapter(mHeaderAndFooterAdapter);
通过这样就可以很方便的使用了