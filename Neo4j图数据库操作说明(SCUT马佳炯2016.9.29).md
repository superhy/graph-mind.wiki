##**1.Neo4j简介**
Neo4j是一个高性能的,NOSQL图形数据库，它将结构化数据存储在**网络**上而不是表中。Neo4j也可以被看作是一个高性能的图引擎，该引擎具有成熟数据库的所有特性。

在一个图中包含两种基本的数据类型：**Nodes（节点）** 和 **Relationships（关系）**。Nodes 和 Relationships 包含**key/value**形式的属性。Nodes通过Relationships所定义的关系相连起来，形成关系型网络结构。
简单来说，这个数据库是由若干节点以及连接他们的边（关系）构成的**有向图**
![例图1][1]

###**1.1节点**
每一个节点都是一个实体，可以给它定义若干个**标签**。例如图1中的节点“身痛/n”，标签名为：bz，这是病症的首字母。一个节点可以同时拥有多个标签，例如一个男教师，同时可以拥有：男性、教师、人，这三个标签。每一个节点可以有多个**属性**，每个属性都是key/value形式的键值对。例如图1中的节点“身痛/n”，就是属性名为 name，值为“身痛/n”的节点。如`name：身痛/n`

###**1.2关系**
关系和节点类似，也是可以定义若干标签和key/value形式的属性。关系是连接不同节点之间的关键所在，关系的建立必须指明**方向**

------
##**2.Neo4j数据库构建**
###**2.1实现功能**
**2.1.1节点的操作：**节点创建、删除、节点标签修改、节点属性增删改查
**2.1.2关系的增删改查：**关系创建、删除、关系属性增删改查
**2.1.3其他相关搜索及应用**
###**2.2程序细节及调用方法**
####2.2.1节点相关操作
**2.2.1.1节点创建**

代码位置：graph-mind项目，`/src/org_ailab_data/graph/neoDataGraphOpt.py`
代码细节：函数`createNode`

![例图2][2]

调用示例：传入参数：1.节点标签名 2.节点属性。返回，创建的节点副本
`node1=neoObj.createNode([u"Person"], {u'name':u'Jerr'})`
**2.2.1.2节点查询**

代码位置：graph-mind项目，`/src/org_ailab_data/graph/neoDataGraphOpt.py`
代码细节：函数`selectNodeElementsFromDB`

![此处输入图片的描述][3]

调用示例：传入参数，1.节点标签 2.相关条件 3.节点属性。返回，节点列表
`nodes = neoObj.selectNodeElementsFromDB("teacher", ["_.age > 37"], {u'name':u'liulijun'})`
**2.2.1.3节点删除**

代码位置：graph-mind项目，`/src/org_ailab_data/graph/neoDataGraphOpt.py`
代码细节：函数`deleteNodeFromDB`

![此处输入图片的描述][4]

调用示例：传入参数，1.节点副本
####2.2.2关系相关操作
**2.2.2.1关系创建**

代码位置：graph-mind项目，`/src/org_ailab_data/graph/neoDataGraphOpt.py`
代码细节：函数`createRelationship`

![此处输入图片的描述][5]

调用示例：传入参数，1.关系的标签 2.起始节点 3.终止节点 4.关系的属性
`relation=neoObj.createRelationship("KNOWS", node1, node2, propertyDic={u'where':u'china'})`

**2.2.2.2关系删除**

代码位置：graph-mind项目，`/src/org_ailab_data/graph/neoDataGraphOpt.py`
代码细节：函数`deleteRelationshipsFromDB`

![此处输入图片的描述][6]

调用示例：传入参数，1.关系
`neoObj.deleteRelationshipsFromDB(rel)`

**2.2.2.3关系查询**

代码位置：graph-mind项目，`/src/org_ailab_data/graph/neoDataGraphOpt.py`
代码细节：函数`selectRelationshipsFromDB`

![此处输入图片的描述][7]

调用示例：传入参数，1.起始节点 2.关系类型 3.终止节点 4.是否不在乎关系的方向 5.限制个数。返回，关系列表
`relationship=neoObj.selectRelationshipsFromDB(node2[0], None, node3[0], True, None)`

**2.2.3.1构建子图及加载数据进入数据库**

代码位置：graph-mind项目，`/src/org_ailab_data/graph/neoDataGraphOpt.py`
代码细节：函数`unionSubGraphs` `constructSubGraphInDB`

![此处输入图片的描述][8]

不管是创建的节点还是关系，都只是存在于程序中的副本，并没有真的写进数据库。写进数据库必须要先把节点和关系构建成一个小的图，然后再加进去
调用示例：
`
node1=neoObj.createNode([u"Person"], {u'name':u'Jerr'})
 #把节点、关系、子图加入数据库，自动过滤掉已存在的，无返回值
neoObj.constructSubGraphInDB(node1)
`

###**2.3目前数据库的内容**
**2.3.1节点信息**

有两类节点，一种是标签名为‘bz’的病症节点，共2283个
一种是标签名为‘sc’的食材节点，共1538个
两种节点都只有一个属性 name 来表示他们的名字

**2.3.2关系信息**

我们数据库里的关系信息有三种，分别是 病症->病症/食材->食材/食材->病症 这三种。但是关系的标签都统一写成‘关联’
关系的属性用次向量来表示两个实体之间的关联程度
如：![此处输入图片的描述][9]
表示的是从‘木耳/n’到‘黑木耳/n’的关系，里面有5个属性
白木耳/nr:0.639062643051,水发/n:0.61585354805,菇类/n:0.566718578339,豆芽/n:0.556107580662,黄花/n:0.547193109989
 


  [1]: http://chuantu.biz/t5/36/1475060510x3340468439.png
  [2]: http://chuantu.biz/t5/36/1475069828x3340468439.png
  [3]: http://chuantu.biz/t5/36/1475070186x3340468439.png
  [4]: http://chuantu.biz/t5/36/1475070791x3340468439.png
  [5]: http://chuantu.biz/t5/36/1475070977x3340468439.png
  [6]: http://chuantu.biz/t5/36/1475071426x3340468439.png
  [7]: http://chuantu.biz/t5/36/1475073032x3340468439.png
  [8]: http://chuantu.biz/t5/36/1475073393x3340468439.png
  [9]: http://chuantu.biz/t5/36/1475075369x3340468439.png
  [10]: http://chuantu.biz/t5/36/1475073032x3340468439.png
  [11]: http://chuantu.biz/t5/36/1475073393x3340468439.png
  [12]: http://chuantu.biz/t5/36/1475073032x3340468439.png