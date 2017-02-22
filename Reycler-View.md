# Endless RecyclerView

### Initialisasi
`ItemAdapter<Model> itemAdapter;`

### Pengunaan
    
    itemAdapter = new ItemAdapter<>();
    
    // Untuk memberikan listener pada item di recyclerView
    // Perhatikan!!! Inisialisasi listener sebelum adapter di set ke recyclerView
    
    // Listener pada container dari view
    itemAdapter.setOnClickListener(new BaseAdapter.OnClickListener<String>() {
            @Override
            public boolean onClick(View v, List<String> stringList, String s, int position) {
                Log.d(TAG, "onClick: " + position + " " + s);
                return false;
            }
        });
    // Listener pada spesifik view di dalam item
    itemAdapter.setItemListener(/*ID dari View*/, new ClickEventListener<String>() {
                    @Override
                    public void onClick(View v, String s, int position) {
                        Log.d(TAG, "onClick: Item " + position + " " + s);
                    }
                });
    itemAdapter.setNew(stringList);
    rvTest.setLayoutManager(new LinearLayoutManager(this));
    rvTest.addItemDecoration(new DividerItemDecoration(this,LinearLayoutManager.VERTICAL));
    rvTest.setAdapter(itemAdapter);
    
    rvTest.addOnScrollListener(new EndlessScrollListener(itemAdapter, 5, 5) {
        @Override
        public void LoadMore(final int currentPage) {
            super.LoadMore(currentPage);
            // Implement your load logic here
        }
    });