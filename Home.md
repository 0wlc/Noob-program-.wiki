## 技术重点与难点的概述
    ### --动态菜单
          > 根据登录的角色动态生成相应的菜单，菜单的生成涉及到角色与菜单连个表的对应关系，两个表的关系通过建立第三个表（中间表）来建 
>           立联系。设定管理员拥有全部的菜单操作权限，其他的角色酌情的可以分配一些菜单操作。
>           
>           具体的实现：简单的口述一下，首先得谈及到数据库的设计，数据库中又一个User表，很直白 这个表就是用户记录表，用户登录的操作是从 
>           该表中获取数据，表中有RoleId这么一个字段，这个字段是外键关联的是Role表，那么这样在用户实现登录的情况下就能获知该用户的角
>           色，也可以说是其所拥有的权限级别。接着通过角色与菜单中间表的巧妙设计不难获得该角色所对应的菜单。

`//查询当前用户的角色(权限)
				List<Menu> uList = menudao.getMenusByRoleId(u.getRoleId());
				
				//<父菜单对象，父菜单对应下的子菜单集合>
				Map<Menu,List<Menu>> map = new TreeMap<Menu,List<Menu>>();
				//装父菜单的临时map<父菜单ID,父菜单对象>
				Map<Long,Menu> temp = new HashMap<Long,Menu>();
				for (Menu menu : uList) {
					if(menu.getMlevel()==1){//一级菜单
						//System.out.println(menu);
						temp.put(menu.getId(),menu);
						map.put(menu,new ArrayList<Menu>());
					}
				}
				
				for (Menu menu : uList) {
					if(menu.getMlevel()==2){
						Menu pm = temp.get(menu.getPid());//父菜单对象
						List<Menu> sList = map.get(pm);//根据父菜单对象获取装它对应子菜单的集合
						if(sList!=null){
							sList.add(menu);
						}
					}
				}`

    ### --权限分配
          > 该功能暂时并没有做到非常完善的程度，只是勉强的实现了一个概念性的功能。不同的角色之间拥有不同的系统操作权限，目前可能只 
>           是凸显在菜单的操作上，对于实际的细节操作并没有再做其他的限制。若需要深入，我想需要从数据库设计着手，增加一些细节操作的管理表。

> 	  权限的具体展示再页面中是以树状图显示，如何去实现的，则是先将所有的菜单获取，再将该角色所拥有的菜单获取，两个数据均存放在 
>           list中，还需提一嘴的是POJO中增加一个Checked，通过比较，重复的则为选中，反之则未选中。
	  
	  `// 临时变量(用于判断哪个菜单当前角色已拥有)
		List<Long> menuIds = new ArrayList<Long>();
		for (Menu m : list2) {
			menuIds.add(m.getId());
		}
		// 在角色拥有的菜单权限上做标记
		for (Menu o : list1) {
			if (menuIds.contains(o.getId())) {
				o.setChecked(true);
			} else {
				o.setChecked(false);
			}
		}`

         >  权限分配的更新操作与显示有着异曲同工之处，更改后的记录与实际的记录做比对，更改的部分则做数据库的更新。

`// 临时变量(用于判断哪个菜单当前角色已拥有)
		List<String> menuIds = new ArrayList<String>();
		for (Menu m : list) {
			menuIds.add(m.getId() + "");
		}
		int i = 0;
		try {
			// 新的菜单ID串(1,2,3,4,5,6)
			String ms = getMenuIds();
			// 新增的菜单选项
			for (String menuId : ms.split(",")) {
				if (!"".equals(menuId) && !menuIds.contains(menuId)) {//
					roledao.addRole2Menu(obj.getId(),
							Long.parseLong(menuId));
				}
			}
			// 删除的菜单选项
			List<String> menuList = Arrays.asList(ms.split(","));
			for (String menuId : menuIds) {
				if (menuId != null && !menuList.contains(menuId)) {//
					roledao.deleteRole2Menu(obj.getId(),
							Long.parseLong(menuId));
				}
			}
			i = 1;
		}`
	
    ### --字典表的设计与用途
          > 系统的数据中有很多数据需要通过下拉框或其他形式去约束，例如 性别：1-男；2-女，这样的数据需要做特别的处理，数据库方面使用数 
>           字来存储，视图则以文字形式展示，同时视图上提交的数据类型必须是整型(1或2)。这里通过设计一个Dict表，用于处理这类特别的字段。

>           再后台代码中将这个表中的数据放在List中，<Key,Value>的键值非常适合视图上的展示以及传值。视图可以通过Spring标签库进行处理， 
>           也可通过其他形式（JSTL或者自定义标签）做处理。

`Map<String,Object> param = new HashMap<>();
		param.put("useFlag",1);
		List<Dict> list = dictDao.list(param);
		//<字典名称,<字典key,字典value>>
		Map<String,Map<String,String>> allMap = 
		new HashMap<String, Map<String,String>>();
		// 循环字典列表，按照字典名称对所有字典进行分类
		for (Dict d : list) {
			String name = d.getName();
			Map<String, String> m = allMap.get(name);
			if (m != null) {
				m.put(d.getDkey(), d.getDval());
			} else {
				// 有顺序的map
				m = new LinkedHashMap<String, String>();
				m.put(d.getDkey(), d.getDval());
				allMap.put(name, m);
			}
		}`

    ### --系统初始化
         >  通过Servlet再项目启动将一些预先使用到的元素先于其他部件加载获取；项目中的路径为绝对路径时，后期的维护工作一个操作冗余，维 
>           护工作量巨大的部分，那么可以在加载的时候就获取项目的统一路径，通过Servlet布置到ServletContext中则可以很好的解决使用绝对路 
>           径的问题；还有就是前面提到的Dict表，其中获取的数据同样可以上传到ServletContext中。
