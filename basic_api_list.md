# AscendC 基础数据结构 API 列表

| API名称 | 功能 | 参数 | 返回值 | 约束 |
| --- | --- | --- | --- | --- |
| AnchorInstanceInfo | 提供了默认的构造函数以及指定了两个数据成员信息的构造函数。 | const uint32_t instance_start, const uint32_t instantiation_num | 返回一个AnchorInstanceInfo对象。 | 无 |
| GetInstanceNum | 获取IR原型定义某个输入对应的实际输入个数。 | 无 | IR原型定义某个输入对应的实际输入个数。 | 无 |
| GetInstanceStart | 获取算子某个IR输入在实际输入中的起始序号（index）。 | 无 | 算子某个IR输入在实际输入中的起始序号（index）。 | 无 |
| SetInstanceStart | 设置算子某个IR输入在实际输入中的起始序号（index）。 | const uint32_t instance_start | 无 | 无 |
| SetInstantiationNum | 设置IR原型定义某个输入对应的实际输入个数。 | const uint32_t instantiation_num | 无 | 无 |
| CompileTimeTensorDesc | CompileTimeTensorDesc类用于描述编译时的Tensor描述信息，包含dtype信息以及 format信息。由于编译时无法确定shape，因此不包含shape信息。该函数为 CompileTimeTensorDesc类的构造函数。 | 无 | 返回一个CompileTimeTensorDesc对象。 | 无 |
| GetDataType | 获取CompileTimeTensorDesc所描述的Tensor的数据类型。 | 无 | 返回Tensor的数据类型。 关于ge::DataType的定义，请参见3.38 DataType。 | 无 |
| GetFormat | 获取编译时Tensor的数据排布格式。 | 无 | 返回数据排布格式。StorageFormat类型，包括原始format和存储format。 | 无 |
| GetOriginFormat | 获取CompileTimeTensorDesc所描述Tensor的原始数据排布格式。 | 无 | CompileTimeTensorDesc所描述Tensor的原始数据排布格式。 | 无 |
| GetStorageFormat | 获取运行时Tensor中存储数据的实际排布格式。 | 无 | 运行时数据的实际排布格式。 | 无 |
| GetExpandDimsType | 获取原始Format向运行时Format转换时的补维规则。 | 无 | 补维规则，请参考2.7 ExpandDimsType。 | 无 |
| SetDataType | 向CompileTimeTensorDesc中设置Tensor的数据类型。 | const ge::DataType data_type | 无 | 无 |
| SetStorageFormat | 向CompileTimeTensorDesc中设置运行时Tensor的数据排布格式。 | const ge::Format format | 无 | 无 |
| SetOriginFormat | 向CompileTimeTensorDesc中设置Tensor的原始数据排布格式。 | const ge::Format format | 无 | 无 |
| SetExpandDimsType | 设置原始Format向运行时Format转换时的补维规则。 | const ExpandDimsType &expand_dims_type | 无 | 无 |
| ComputeNodeInfo<br>operator= | ComputeNodeInfo类的构造函数。 | const ComputeNodeInfo &<br>ComputeNodeInfo && | 无 | POD类型，当前不允许通过调用构造函数显式构造，可通过显式申请内存构造。 |
| GetNodeType | 获取算子的类型。 | 无 | 算子的类型。 | 无 |
| GetNodeName | 获取算子的名称。 | 无 | 返回算子的名称。 | 无 |
| GetIrInputsNum | 获取算子IR原型定义中的输入个数。 | 无 | IR原型中定义的输入个数，size_t类型。 | 无 |
| GetIrOutputsNum | 获取算子IR原型定义中的输出个数。 | 无 | IR原型中定义的输出个数，size_t类型。 | 无 |
| GetInputsNum | 获取算子在网络中的实际输入个数。 | 无 | 算子的实际输入个数。 | 无 |
| GetOutputsNum | 获取算子在网络中的实际输出个数。 | 无 | 算子的实际输出个数。 | 无 |
| GetInputInstanceInfo | 根据算子IR原型中的输入索引，获取对应的实例化对象。 | const size_t ir_index | 返回const类型的实例化对象的地址。 | 无 |
| GetOutputInstanceInfo | 根据算子IR原型中的输出索引，获取对应的实例化对象。 | const size_t ir_index | 返回const类型的实例化对象的地址。 | 无 |
| GetInputTdInfo | 根据输入索引信息，获取算子的对应输入Tensor描述，注意，编译时无法确定的shape 信息不在Tensor描述中（由于编译时无法确定shape，因此该Tensor描述里不包含 shape信息）。 | const size_t index | 返回const类型的Tensor描述信息。 | 无 |
| GetOutputTdInfo | 获取算子指定输出的Tensor描述，注意，编译时无法确定的shape信息不在Tensor描述 中（由于编译时无法确定shape，因此该Tensor描述里不包含shape信息）。 | const size_t index | 返回const类型的Tensor描述信息。 | 无 |
| GetAttrs | 获取算子的属性值。 | 无 | 所有IR原型定义的属性值，为const类型的对象，属性值按照IR原型定义的顺序依次保 存。 | 无 |
| SetNodeType | 设置算子的类型。 | const ge::char_t *node_type | 无 | 无 |
| SetNodeName | 设置该ComputeNodeInfo对应的算子的名称。 | const ge::char_t *node_name | 无 | 无 |
| MutableInputInstanceInfo | 根据算子IR原型中的输入索引，获取对应的实例化对象。 | const size_t ir_index | 返回的实例化对象的地址。返回对象为非const。 | 无 |
| MutableOutputInstanceInfo | 根据算子IR原型中的输出索引，获取对应的实例化对象。 | const size_t ir_index | 返回的实例化对象的地址。返回对象为非const。 | 无 |
| MutableInputTdInfo | 根据输入索引信息，获取算子的对应输入Tensor描述，注意，编译时无法确定的shape 信息不在Tensor描述中（由于编译时无法确定shape，因此该Tensor描述里不包含 shape信息）。 | const size_t index | 返回Tensor描述。返回对象为非const。 | 无 |
| MutableOutputTdInfo | 获取算子的输出Tensor描述，注意，编译时无法确定的shape信息不在Tensor描述中 （由于编译时无法确定shape，因此该Tensor描述里不包含shape信息）。 | const size_t index | Tensor描述，返回对象为非const。 | 无 |
| MutableAttrs | 获取算子的属性值，仅在算子IR原型定义和调用IMPL_OP宏注册的属性值会被返回， 其他属性值被丢弃。 本方法与GetAttrs的区别在于可以返回非const的属性对象。 | 无 | 所有IR原型定义过的属性值以及通过IMPL_OP宏注册的属性值，属性值按照IR原型定 义的顺序依次保存。返回对象为非const。 | 无 |
| Init | 初始化ComputeNodeInfo类。 | const size_t ir_inputs_num, const size_t inputs_num, const size_t outputs_num, const ge::char_t *node_name, const ge::char_t *node_type<br>const size_t ir_inputs_num, const size_t ir_outputs_num, const size_t inputs_num, const size_t outputs_num, const size_t attr_size, const ge::char_t *node_name, const ge::char_t *node_type | 无 | 无 |
| CalcSize | 用于计算算子对应的ComputeNodeInfo需要预分配的内存空间大小。 ComputeNodeInfo的内存空间是平铺式的，内存依次存放ComputeNodeInfo自身的数 据成员、算子IR原型定义输入个数的Anchor信息、实际输入个数和输出个数的编译阶 段的Tensor描述信息以及属性信息。该函数的计算结果不包含属性信息所占的内存空 间大小。 | const size_t ir_inputs_num, const size_t inputs_num, const size_t outputs_num, size_t &total_size<br>const size_t ir_inputs_num, const size_t ir_outputs_num, const size_t inputs_num, const size_t outputs_num, size_t &total_size | 返回值为graphStatus类型（uint32_t），其不同的状态取值说明如下： 状态 值 说明 ge::GRAPH_SUCCESS 0 执行成功。 ge::GRAPH_PARAM_IN VALID 503316 49 执行失败，参数无效，校验未通过。 | 无 |
| GetContext | 根据指定类型获取对应的Context指针。 | 无 | 返回指向Context的指针，ContextBuilder、ContextHolder以及Context之间的关系如 下表所示： 表 2-1 ContextBuilder、ContextHolder 以及 Context 之间的关系 ContextBuilder Holder Context OpInferDataTypeConte xtBuilder ContextHolder<InferDataType Context> InferDataTypeContext OpInferShapeContextB uilder ContextHolder<InferShapeCo ntext> InferShapeContext OpInferShapeRangeCo ntextBuilder ContextHolder<InferShapeRa ngeContext> InferShapeRangeCont ext OpKernelContextBuilde r ContextHolder<KernelContext > KernelContext OpTilingContextBuilder ContextHolder<TilingContext > TilingContext OpTilingParseContextB uilder ContextHolder<TilingParseCo ntext> TilingParseContext | 无 |
| Init | 初始化ContinuousVectorVector类。 | const size_t capacity | 无 | 无 |
| Add | 新增一个ContinuousVector元素，其中新增ContinuousVector元素的容量为 inner_vector_capacity。 | size_t inner_vector_capacity | 新增ContinuousVector元素的首地址。 | 无 |
| Get | 获取第index个元素的首地址。 | const size_t index | 第index个元素的首地址。 | 无 |
| GetSize | 获取当前存放的实际元素数量。 | 无 | 当前存放的实际元素数量。 | 无 |
| GetOverHeadLength | 获取数据描述信息的长度。 | const size_t capacity | 数据描述信息的长度。 | 无 |
| Create | 创建一个ContinuousVector实例，ContinuousVector不支持动态扩容。 | size_t capacity, size_t &total_size<br>const size_t capacity | 指向本实例的指针。 | 无 |
| Init | 使用最大容量初始化本实例。 | const size_t capacity | 无 | 无 |
| GetSize | 获取当前保存的元素个数。 | 无 | 当前保存的元素个数。 | 无 |
| SetSize | 设置当前保存的元素个数。 | const size_t size | 成功时返回ge::GRAPH_SUCCESS。 设置的size>capacity时，返回失败ge::GRAPH_FAILED。 | 无 |
| GetCapacity | 获取最大可保存的元素个数。 | 无 | 最大可保存的元素个数。 | 无 |
| GetData | 获取首个元素的指针地址，[GetData(), reinterpret_cast<T *>(GetData()) + GetSize()) 中的数据即为当前容器中保存的数据。 | 无 | 首个元素的指针地址。 | 无 |
| MutableData | 获取首个元素的指针地址，[MutableData(), reinterpret_cast<T *>(MutableData()) + GetSize()) 中的数据即为当前容器中保存的数据。 与2.6.7 GetData接口相比，指针地址指向的内容可以修改。 | 无 | 首个元素的指针地址。 | 无 |
| ExpandDimsType | 创建一个补维规则。 | 0U<br>const ge::char_t *const expand_dims_type<br>const int64_t reshape_type_mask | 返回一个ExpandDimsType对象。 | 无 |
| operator== | 判断本补维规则对象与另一个对象是否一致。 | const ExpandDimsType &other | true表示一致，false表示不一致。 | 无 |
| GetFullSize | 获取补维后的dim数。 | 无 | 返回补维规则的长度，或者说是补维规则描述的维度。 | 无 |
| SetExpandIndex | 将第index轴设置为补维轴。 | const AxisIndex index | 无 | 无 |
| IsExpandIndex | 基于补维后的shape，判断指定的index轴是否为补维轴。 | const AxisIndex index | ● true 代表指定的轴为补维轴。 ● false 代表指定的轴为原始轴。 | 无 |
| Expand（输出新 shape） | 对shape做补维，并将补维后的结果写入指定的输出shape对象。 | const Shape &shape, Shape &out_shape | 补维成功返回ge::GRAPH_SUCCESS；失败则返回ge::GRAPH_FAILED。 关于ge::graphStatus类型的定义，请参见3.37 ge::graphStatus。 | 无 |
| Expand（更改原 shape） | 对shape做补维，并将补维后的结果直接更新原shape对象。 | Shape &shape | 补维成功返回ge::GRAPH_SUCCESS。 关于ge::graphStatus类型的定义，请参见3.37 ge::graphStatus。 | 无 |
| GetExecuteMode | 返回当前算子运行的执行模式。 | 无 | 返回ExecuteMode枚举值，表示当前算子的运行模式。 enum class ExecuteMode { kStaticOffloadExecute, // 静态图模式执行 kDynamicExecute, //动态图模式执行 kEnd //end }; | 无 |
| IsConstInput | 用于判断某个输入张量是否为常量数据。 | const ge::AscendString &name | true表示该输入是常量；false表示是动态输入（如输入数据、中间结果等）。 | 无 |
| GetInputShape | 获取算子输入张量的实际存储形状。 | int64_t index | 返回StorageShape结构体，表示该输入张量的存储形状。 | 使用时必须确保：不要对返回的StorageShape做修改，也不要试图释放它。 |
| GetOutputShape | 获取算子输出张量的实际存储形状。 | int64_t index | 返回StorageShape结构体，表示该输出Shape的存储形状。 | 使用时必须确保：不要对返回的StorageShape做修改，也不要试图释放它。 |
| SetAttachedStreamInfos | 为当前算子附着一组Stream信息，用于指定该算子在哪个执行流（Stream）上运行。 | std::vector<StreamInfo> &stream_info_vec | 返回graphStatus状态码。 | 无 |
| GetAttachedStreamInfos | 返回当前算子绑定的所有StreamInfo列表。 | 无 | 返回当前算子绑定的所有StreamInfo列表。 | 无 |
| GetStreamId | 返回当前算子绑定的StreamId。 | 无 | 返回当前算子绑定的StreamId。 | 只有在每个算子只能绑定一个Stream的前提下可以使用该接口。 |
| SetSyncResInfos | 将传入的同步资源信息列表（sync_info_vec）设置到当前对象中，用于配置图执行时 的同步资源行为。 | std::vector<SyncResInfo> &sync_info_vec | 返回graphStatus状态码。 | 无 |
| GetSyncResInfos | 返回当前对象中保存的全部同步资源信息（SyncResInfo列表），用于查询或外部使 用。 | 无 | 返回当前对象中保存的全部同步资源信息（SyncResInfo列表）。 | 无 |
| GetWorkspaceBytes | 获取Workspace大小。 | 无 | 返回Workspace大小配置信息。 | 无 |
| SetWorkspaceBytes | 设置Workspace大小。 | const std::vector<int64_t> &workspace_bytes | 无 | 无 |
| GetOpId | 获取当前算子的唯一标识ID。 | 无 | 返回一个int64_t类型的整数，代表这个算子在计算图中的唯一编号。 | 无 |
| SetListStr | 设置字符串列表类型的属性值到算子中。 | const std::string &attr_name, const std::vector<std::string> &list | 返回graphStatus状态码。 | 无 |
| GetStrAttrVal | 获取算子的字符串类型的属性值。 | const char *attr_name, ge::AscendString &val | 表示是否成功获取到该属性。 | 无 |
| SetStrAttrVal | 设置一个字符串类型的属性值到算子中。 | const char *attr_name, const char *val | 表示是否成功设置该属性值。 | 无 |
| GetIntAttrVal | 获取算子整数类型的属性值。 | const char *attr_name, int64_t &val | 表示是否成功获取到该属性。 | 无 |
| SetIntAttrVal | 设置一个整数类型的属性值到算子中。 | const char *attr_name, const int64_t val | 表示是否成功设置该属性值。 | 无 |
| GetInputDesc | 根据算子输入索引获取对应输入的tensor描述信息。这里的输入索引是指算子实例化 后实际的索引，不是原型定义中的索引。 | const size_t index | 输入TensorDesc的指针，当输入index非法时，返回空指针。 关于CompileTimeTensorDesc的定义，请参见2.2 CompileTimeTensorDesc。 | 无 |
| GetOutputDesc | 根据算子输出索引获取对应输出的tensor描述信息。这里的输出索引是指算子实例化 后实际的索引，不是原型定义中的索引。 | const size_t index | 输出TensorDesc的指针，当输入index非法时，返回空指针。 关于CompileTimeTensorDesc的定义，请参见2.2 CompileTimeTensorDesc。 | 无 |
| GetOptionalInputDesc | 根据算子原型定义中的输入索引获取对应可选输入的tensor描述信息。 | const size_t ir_index | 输入TensorDesc的指针，当输入index非法时，或该INPUT没有实例化时，返回空指 针。 关于CompileTimeTensorDesc的定义，请参见2.2 CompileTimeTensorDesc。 | 无 |
| GetDynamicInputDesc | 根据算子原型定义中的输入索引获取对应动态输入的tensor描述信息。 | const size_t ir_index, const size_t relative_index | CompileTimeTensorDesc指针，index或relative_index非法时，返回空指针。 关于CompileTimeTensorDesc的定义，请参见2.2 CompileTimeTensorDesc。 | 无 |
| GetRequiredInputDesc | 根据算子原型定义中的输入索引获取对应必选输入的tensor描述信息。 | const size_t ir_index | CompileTimeTensorDesc指针，index非法时，返回空指针。 关于CompileTimeTensorDesc的定义，请参见2.2 CompileTimeTensorDesc。 | 无 |
| GetIrInputInstanceInfo | 根据算子原型定义中的输入索引获取对应输入的实例化信息。 | const size_t ir_index | 指定输入的实例化信息。 关于AnchorInstanceInfo的定义，请参见2.1 AnchorInstanceInfo。 | 无 |
| GetIrOutputInstanceInfo | 根据算子原型定义中的输出索引获取对应输出的实例化信息。 | const size_t ir_index | 指定输入的实例化信息。 关于AnchorInstanceInfo的定义，请参见2.1 AnchorInstanceInfo。 | 无 |
| GetComputeNodeInputNum | 获取算子的输入个数。 | 无 | 算子的输入个数。 | 无 |
| GetComputeNodeOutputNum | 获取算子的输出个数。 | 无 | 算子的输出个数。 | 无 |
| GetAttrs | 获取算子的属性值，仅在算子IR原型定义中的属性值会被返回，其他属性值被丢弃。 | 无 | 所有IR原型定义的属性值，为const类型的对象，属性值按照IR原型定义的顺序依次保 存。 | 无 |
| GetNodeType | 获取算子的类型。 | 无 | 算子的类型。 | 无 |
| GetNodeName | 获取算子的名称。 | 无 | 算子的名称。 | 无 |
| GetComputeNodeInfo | 获取本Kernel对应的计算节点的信息。 图执行时本质上是执行图上的一个个节点的Kernel在执行。本方法能够从 KernelContext中获取保存的ComputeNodeInfo，而ComputeNodeInfo中包含 InputDesc等信息。 | 无 | 计算节点的信息。 关于ComputeNodeInfo的定义，请参见2.3 ComputeNodeInfo。 | 无 |
| GetKernelName | 获取本kernel的名称。 | 无 | 本kernel的name。 | 无 |
| GetKernelType | 获取本kernel的类型。 | 无 | 本kernel的type。 | 无 |
| GetExtendInfo | 获取本kernel的扩展信息。 | 无 | 本kernel的扩展信息。 关于KernelExtendInfo类型的定义，请参见2.40 内部关联接口KernelExtendInfo类。 | 无 |
| GetInputDataType | 根据算子输入索引获取对应输入的数据类型。这里的输入索引是指算子实例化后实际 的索引，不是原型定义中的索引。 | const size_t index | 返回指定输入的数据类型。 若输入index非法，返回DT_UNDEFINED。 | 无 |
| GetOptionalInputDataType | 根据算子原型定义中的输入索引获取对应可选输入的数据类型。 | const size_t ir_index | 返回指定输入的数据类型，若输入的ir_index非法或该输入没有实例化，返回 DT_UNDEFINED。 | 无 |
| GetDynamicInputDataType | 根据算子原型定义中的输入索引获取对应动态输入的数据类型。 | const size_t ir_index, const size_t relative_index | 返回指定输入的数据类型，若输入的ir_index或者relative_index非法，返回 DT_UNDEFINED。 | 无 |
| GetRequiredInputDataType | 根据算子原型定义中的输入索引获取对应必选输入的数据类型。 | const size_t ir_index | 返回指定输入的数据类型，若输入的ir_index非法，返回DT_UNDEFINED。 | 无 |
| GetOutputDataType | 根据算子输出索引获取对应输出的数据类型。这里的输出索引是指算子实例化后实际 的索引，不是原型定义中的索引。 | const size_t index | 返回指定输出的数据类型，index非法时，返回DT_UNDEFINED。 | 无 |
| SetOutputDataType | 根据输出索引，设置指定输出的数据类型。 | const size_t index, const ge::DataType datatype | 返回设置的结果状态，状态说明请参见3.37 ge::graphStatus。 index非法时，返回失败。 | 无 |
| GetInputFormat | 根据算子输入索引获取对应的输入Format指针。这里的输入索引是指算子实例化后实 际的索引，不是原型定义中的索引。 | const size_t index | 输入Format指针，index非法时，返回空指针。 关于StorageFormat类型的定义，请参见3.18-StorageFormat。 | 无 |
| GetRequiredInputFormat | 根据算子原型定义中的输入索引获取对应的必选输入Format指针。 | const size_t ir_index | 输入Format指针，ir_index非法时，返回空指针。 关于StorageFormat类型的定义，请参见2.26 StorageFormat。 | 无 |
| GetOptionalInputFormat | 根据算子原型定义中的输入索引获取对应的可选输入Format指针。 | const size_t ir_index | 输入Format指针，ir_index非法或该输入没有实例化时，返回空指针。 关于StorageFormat类型的定义，请参见2.26 StorageFormat。 | 无 |
| GetDynamicInputFormat | 根据算子原型定义中的输入索引获取对应的动态输入Format指针。 | const size_t ir_index, const size_t relative_index | 输入Format指针，ir_index或relative_index非法时，返回空指针。 关于StorageFormat类型的定义，请参见2.26 StorageFormat。 | 无 |
| GetInputShape | 根据算子输入索引获取对应的输入Shape指针。这里的输入索引是指算子实例化后实际 的索引，不是原型定义中的索引。 | const size_t index | 输入Shape指针，index非法时，返回空指针。 关于Shape类型的定义，请参见2.25 Shape。 | 无 |
| GetRequiredInputShape | 根据算子原型定义中的输入索引获取对应的必选输入Shape指针。 | const size_t ir_index | 输入Shape指针，ir_index非法时，返回空指针。 关于Shape类型的定义，请参见2.25 Shape。 | 无 |
| GetOptionalInputShape | 根据算子原型定义中的输入索引获取对应的可选输入Shape指针。 | const size_t ir_index | 返回输入Shape的指针，输入ir_index非法或该输入没有实例化时，返回空指针。 关于Shape类型的定义，请参见2.25 Shape。 | 无 |
| GetDynamicInputShape | 根据算子原型定义中的输入索引获取对应的动态输入Shape指针。 | const size_t ir_index, const size_t relative_index | 输入Shape指针，ir_index或relative_index非法时，返回空指针。 关于Shape类型的定义，请参见2.25 Shape。 | 无 |
| GetInputTensor | 根据算子输入索引获取对应的输入Tensor指针。这里的输入索引是指算子实例化后实 际的索引，不是原型定义中的索引。 | const size_t index | 输入Tensor指针，index非法时，返回空指针。 关于Tensor类型的定义，请参见2.33 Tensor。 | 无 |
| GetRequiredInputTensor | 根据算子原型定义中的输入索引获取对应的必选输入Tensor指针。 | const size_t ir_index | 输入Tensor指针，ir_index非法时，返回空指针。 关于Tensor类型的定义，请参见2.33 Tensor。 | 无 |
| GetOptionalInputTensor | 根据算子原型定义中的输入索引获取对应的可选输入Tensor指针。 | const size_t ir_index | 输入Tensor指针，index非法或该输入没有实例化时，返回空指针。 关于Tensor类型的定义，请参见2.33 Tensor。 | 无 |
| GetDynamicInputTensor | 根据算子原型定义中的输入索引获取对应的动态输入Tensor指针。 | const size_t ir_index, const size_t relative_index | 输入Tensor指针，ir_index或relative_index非法时，返回空指针。 关于Tensor类型的定义，请参见2.33 Tensor。 | 无 |
| GetOutputFormat | 根据算子输出索引获取对应的输出Format指针。这里的输出索引是指算子实例化后实 际的索引，不是原型定义中的索引。 | const size_t index | 输出Format指针，index非法时，返回空指针。 关于StorageFormat类型的定义，请参见2.26 StorageFormat。 | 无 |
| GetRequiredOutputFormat | 根据算子原型定义中的输出索引获取对应的必选输出Format指针。 | const size_t ir_index | 输出Format指针，ir_index非法时，返回空指针。 关于StorageFormat类型的定义，请参见2.26 StorageFormat。 | 无 |
| GetDynamicOutputFormat | 根据算子原型定义中的输出索引获取对应的动态输出Format指针。 | const size_t ir_index, const size_t relative_index | 返回输出Format指针，ir_index或relative_index非法时，返回空指针。 关于StorageFormat类型的定义，请参见2.26 StorageFormat。 | 无 |
| GetInputShape | 根据算子输入索引获取对应的输入shape指针。这里的输入索引是指算子实例化后实际 的索引，不是原型定义中的索引。 | const size_t index | 输入shape指针，index非法时，返回空指针。 关于Shape类型的定义，请参见2.25 Shape。 | 无 |
| GetInputTensor | 根据算子输入索引获取对应的输入tensor指针。这里的输入索引是指算子实例化后实 际的索引，不是原型定义中的索引。 | const size_t index | 返回指向输入Tensor指针，当输入index非法时，返回空指针。 关于Tensor类型的定义，请参见2.33 Tensor。 | 仅在设置数据依赖时可以获取tensor的数据地址。如果输入没有被设置为数据依赖， 调用此接口获取tensor时，只能在tensor中获取到正确的shape、format、datatype信 息，无法获取到真实的tensor数据地址（获取到的地址为nullptr）。 |
| GetOptionalInputShape | 根据算子原型定义中的输入索引获取对应的可选输入shape指针。 | const size_t ir_index | 返回输入shape的指针，输入ir_index非法，或该输入没有实例化时，返回空指针。 关于Shape类型的定义，请参见2.25 Shape。 | 无 |
| GetOptionalInputTensor | 根据算子原型定义中的输入索引获取对应的可选输入tensor指针。 | const size_t ir_index | 指定ir_index的输入tensor指针，当输入ir_index非法或该INPUT没有实例化时，返回空 指针。 关于Tensor类型的定义，请参见2.33 Tensor。 | 仅在设置数据依赖时可以获取tensor的数据地址。如果输入没有被设置为数据依赖， 调用此接口获取tensor时，只能在tensor中获取到正确的shape、format、datatype信 息，无法获取到真实的tensor数据地址（获取到的地址为nullptr）。 |
| GetDynamicInputShape | 根据算子原型定义中的输入索引获取对应的动态输入shape指针。 | const size_t ir_index, const size_t relative_index | 返回指定输入的shape指针，若输入的ir_index或者relative_index非法，返回空指针。 关于Shape类型的定义，请参见2.25 Shape。 | 无 |
| GetDynamicInputTensor | 根据算子原型定义中的输入索引获取对应的动态输入tensor指针。 | const size_t ir_index, const size_t relative_index | 指定的输入tensor指针，ir_index或relative_index非法时，返回空指针。 关于Tensor类型的定义，请参见2.33 Tensor。 | 仅在设置数据依赖时可以获取tensor的数据地址。如果输入没有被设置为数据依赖， 调用此接口获取tensor时，只能在tensor中获取到正确的shape、format、datatype信 息，无法获取到真实的tensor数据地址（获取到的地址为nullptr）。 |
| GetRequiredInputShape | 根据算子原型定义中的输入索引获取对应的必选输入shape指针。 | const size_t ir_index | 返回指定输入的shape指针，若输入的ir_index非法，返回空指针。 关于Shape类型的定义，请参见2.25 Shape。 | 无 |
| GetRequiredInputTensor | 根据算子原型定义中的输入索引获取对应的必选输入tensor指针。 | const size_t ir_index | 返回指定输入的tensor指针，若输入的ir_index非法，返回空指针。 关于Tensor类型的定义，请参见2.33 Tensor。 | 仅在设置数据依赖时可以获取tensor的数据地址。如果输入没有被设置为数据依赖， 调用此接口获取tensor时，只能在tensor中获取到正确的shape、format、datatype信 息，无法获取到真实的tensor数据地址（获取到的地址为nullptr）。 |
| GetOutputShape | 根据算子输出索引获取对应的输出Shape指针。这里的输出索引是指算子实例化后实际 的索引，不是原型定义中的索引。 | const size_t index | 返回指定的输出Shape指针，输入index非法时，返回空指针。 关于Shape类型的定义，请参见2.25 Shape。 | 无 |
| GetInputShapeRange | 根据算子输入索引获取对应的输入shape range指针。这里的输入索引是指算子实例化 后实际的索引，不是原型定义中的索引。 | const size_t index | 输入shape range指针，index非法时，返回空指针。 | 无 |
| GetInputTensorRange | 根据算子输入索引获取对应的输入tensor range指针。这里的输入索引是指算子实例化 后实际的索引，不是原型定义中的索引。 | const size_t index | TensorRange类型指针，定义如下： using TensorRange = Range<Tensor>; index非法时，返回空指针。 | 如果输入没有被设置为数据依赖，调用此接口获取tensor range时，只能在tensor中获 取到正确的shape、format、datatype信息，无法获取到真实的tensor数据地址（获取 到的地址为nullptr）。 |
| GetOptionalInputTensorRange | 根据算子原型定义中的输入索引获取对应的可选输入tensor range指针。 | const size_t ir_index | TensorRange类型指针，定义如下： using TensorRange = Range<Tensor>; ir_index非法，或该INPUT没有实例化时，返回空指针。 | 如果输入没有被设置为数据依赖，调用此接口获取tensor range时，只能在tensor中获 取到正确的shape、format、datatype信息，无法获取到真实的tensor数据地址（获取 到的地址为nullptr）。 |
| GetDynamicInputTensorRange | 根据算子原型定义中的输入索引获取对应的动态输入tensor range指针。 | const size_t ir_index, const size_t relative_index | TensorRange类型指针，定义如下： using TensorRange = Range<Tensor>; ir_index或relative_index非法时，返回空指针。 | 如果输入没有被设置为数据依赖，调用此接口获取tensor range时，只能在tensor中获 取到正确的shape、format、datatype信息，无法获取到真实的tensor数据地址（获取 到的地址为nullptr）。 |
| GetOptionalInputShapeRange | 根据算子原型定义中的输入索引获取对应的可选输入shape range指针。 | const size_t ir_index | 返回shape range指针，ir_index非法，或该INPUT没有实例化时，返回空指针。 | 无 |
| GetDynamicInputShapeRange | 根据算子原型定义中的输入索引获取对应的动态输入shape range指针。 | const size_t ir_index, const size_t relative_index | shape range指针，ir_index或relative_index非法时，返回空指针。 | 无 |
| GetRequiredInputShapeRange | 根据算子原型定义中的输入索引获取对应的必选输入shape range指针。 | const size_t ir_index | shape range指针，ir_index非法时，返回空指针。 | 无 |
| GetRequiredInputTensorRange | 根据算子原型定义中的输入索引获取对应的必选输入tensor range指针。 | const size_t ir_index | TensorRange类型指针，定义如下： using TensorRange = Range<Tensor>; ir_index非法时，返回空指针。 | 如果输入没有被设置为数据依赖，调用此接口获取tensor range时，只能在tensor中获 取到正确的shape、format、datatype信息，无法获取到真实的tensor数据地址（获取 到的地址为nullptr）。 |
| GetOutputShapeRange | 根据算子输出索引获取对应的输出shape range指针。这里的输出索引是指算子实例化 后实际的索引，不是原型定义中的索引。 | const size_t index | 输出shape range指针，index非法时，返回空指针。 | 无 |
| GetInputShape | 获取算子输入张量的实际存储形状。 | int64_t index | 返回StorageShape结构体，表示该输入张量的存储形状。 | 使用时必须确保：不要对返回的StorageShape做修改，也不要试图释放它。 |
| GetOutputShape | 获取算子输出张量的实际存储形状。 | int64_t index | 返回StorageShape结构体，表示该输出张量的存储形状。 | 使用时必须确保：不要对返回的StorageShape做修改，也不要试图释放它。 |
| OpType | 设置算子类型，用于构造各子类Context的基类ExtendedKernelContext中 ComputeNodeInfo信息。 | const ge::AscendString &op_type | 返回子类对象T类型的引用，用于支持子类链式调用。 | 无 |
| OpName | 设置算子名称，用于构造各子类Context的基类ExtendedKernelContext中 ComputeNodeInfo信息。 | const ge::AscendString &op_name | 返回子类对象T类型的引用，用于支持子类链式调用。 | 无 |
| IONum | 设置算子输入输出IR原型个数，用于构造各子类Context的基类 ExtendedKernelContext中ComputeNodeInfo信息。该接口默认每个IR原型输入输出 的实例个数为1。 | size_t input_ir_num, size_t output_ir_num | 返回子类对象T类型的引用，用于支持子类链式调用。 | 此接口与IOInstanceNum接口互斥。仅需调用2种接口的一种即可，以先调用的接口 为准。 |
| IOInstanceNum | 当输入IR原型实例个数不为1时（一般是可选输入或动态输入场景），需要设置算子每 个输入IR原型的实例个数，用于构造各子类Context的基类ExtendedKernelContext中 ComputeNodeInfo信息。 | const std::vector<uint32_t> &input_instance_num, const std::vector<uint32_t> &output_instance_num | 返回子类对象T类型的引用，用于支持子类链式调用。 | 此接口与IONum接口互斥。仅需调用2种接口的一种即可，以先调用的接口为准。 |
| AppendAttr | 追加算子IR原型的属性信息，下标从0开始，用于构造各子类Context的基类 ExtendedKernelContext中的ExtendedInfo信息。 构造完成后，通过Context的基类接口GetAttr获取到的RuntimeAttrs中属性的顺序与 构造时追加的顺序一致。 例如： bool attr0 = true; int64_t attr1 = 1; vector<int64_t> attr2 = {1, 2, 3, 4}; context_builder.AppendAttr(attr0).AppendAttr(attr1).AppendAttr(attr2); Build构造完成后结果如下： ctx->GetAttrs()->GetBool(0) -> attr0, ctx->GetAttrs()->GetInt(1) -> attr1, ctx->GetAttrs()->GetListInt(2) -> attr2 | bool attr<br>int64_t attr<br>float attr<br>const ge::AscendString &attr<br>const std::vector<bool> &attr<br>const std::vector<int64_t> &attr<br>const std::vector<float> &attr<br>const std::vector<ge::AscendString> &attr<br>const std::vector<std::vector<int64_t>> &attr | 返回子类对象T类型的引用，用于支持子类链式调用。 | 无。 2.16 OpImplRegisterV2 |
| OpImplRegisterV2<br>operator=<br>~OpImplRegisterV2 | OpImplRegisterV2类作为注册接口类，提供了一系列算子原型注册接口，供用户注册 指定算子类型的Tiling函数、Infershape函数、私有属性等信息。 | const ge::char_t *op_type<br>OpImplRegisterV2 &&register_data<br>const OpImplRegisterV2 &register_data<br>const OpImplRegisterV2 &<br>OpImplRegisterV2 && | 一个用于算子注册的OpImplRegisterV2对象。 | 无 |
| InferShape | 注册算子的InferShape函数。 用户需要为算子编写一个InferShapeKernelFunc类型的函数，并使用该接口进行注 册。 InferShapeKernelFunc类型定义如下： using InferShapeKernelFunc = UINT32 (*)(InferShapeContext *); InferShape函数的原型是确定的，其接受一个InferShapeContext类型作为输入，在此 context上，可以获取到输入、输出的shape指针等内容（算子原型定义上的输入、输 出、属性信息）。InferShape成功后，返回ge::GRAPH_SUCCESS，其他返回值被认为 推导失败。推导失败后，执行过程结束退出。 | InferShapeKernelFunc infer_shape_func | 返回算子的OpImplRegisterV2对象，该对象新增注册了InferShape函数 infer_shape_func。 | 无 |
| InferShapeRange | 注册算子的InferShapeRange函数。 用户需要为算子编写一个InferShapeRangeKernelFunc类型的函数，并使用该接口进行 注册。 InferShapeRangeKernelFunc类型定义如下： using InferShapeRangeKernelFunc = UINT32 (*)(InferShapeRangeContext *); InferShapeRange函数的原型是确定的，其接受一个InferShapeRangeContext类型作 为输入，在此context上，可以获取到输入、输出的shape指针等内容（算子原型定义 上的输入、输出、属性信息）。InferShapeRange成功后，返回 ge::GRAPH_SUCCESS，其他返回值被认为推导失败。推导失败后，执行过程结束退 出。 | InferShapeRangeKernelFunc infer_shape_range_func | 返回算子的OpImplRegisterV2对象，该对象新增注册了InferShapeRange函数 infer_shape_range_func。 | 无 |
| InferDataType | 注册算子的InferDataType函数。 用户需要为算子编写一个InferDataTypeKernelFunc类型的函数，并使用该接口进行注 册。 InferDataTypeKernelFunc类型定义如下： using InferDataTypeKernelFunc = UINT32 (*)(InferDataTypeContext *); | InferDataTypeKernelFunc infer_datatype_func | 返回算子的OpImplRegisterV2对象，该对象新增注册了InferDataType函数 infer_datatype_func。 | 无 |
| InferFormat | 注册算子的InferFormat函数。 对于部分格式敏感的Cube算子，使用更适应底层硬件的内部格式，可以带来较大的性 能收益，所以开发者需要实现InferFormat函数并注册。 | InferFormatFunc infer_format_func | 返回算子的OpImplRegisterV2对象，该对象新增注册了InferFormat函数 infer_format_func。 | 无 |
| Tiling | 注册算子的Tiling函数。 用户需要为算子编写一个TilingKernelFunc类型的函数，并使用该接口进行注册。同时 可以指定tiling数据的最大长度，缺省值为2048字节。 TilingKernelFunc类型定义如下： using TilingKernelFunc = UINT32 (*)(TilingContext *); | TilingKernelFunc tiling_func, size_t max_tiling_data_size = 2048 | 返回算子的OpImplRegisterV2对象，该对象新增注册了Tiling函数tiling_func。 | 无 |
| PrivateAttr | 用于注册算子的私有属性。 算子的属性包含属性名以及属性值。 通常情况下，注册算子的私有属性时用户需要同时指定私有属性的名字private_attr以 及该属性的值private_attr_val，此处称为场景一。但是考虑到算子可能已经存在某个 属性的场景，因此也支持用户在设置该属性时只设置属性名的做法，称为场景二。所 以提供了两种类型的注册函数，分别对应上述两种场景。 对于场景一，若算子已存在某个属性，且用户重新设置了该属性值，那么该算子的已 有属性值将被用户注册的属性覆盖。 对于场景二，如果算子不存在某个属性，且用户仅设置了属性名，那么在后续获取算 子私有属性列表流程时会存在该属性无法找到的错误。 | const ge::char_t *private_attr<br>const ge::char_t *private_attr, int64_t private_attr_val<br>const ge::char_t *private_attr, const std::vector<int64_t> &private_attr_val<br>const ge::char_t *private_attr, const ge::char_t *private_attr_val<br>const ge::char_t *private_attr, ge::float32_t private_attr_val<br>const ge::char_t *private_attr, bool private_attr_val<br>const ge::char_t *private_attr, const std::vector<ge::float32_t> &private_attr_val | 返回算子的OpImplRegisterV2对象，该对象新增注册了私有属性。 | 无 |
| TilingParse | 注册算子的TilingParse函数，用于解析算子编译阶段生成的算子信息JSON文件，在注 册时需要注册算子自行指定数据类型T，该数据类型用于保存解析后的算子信息。 用户需要为算子编写一个KernelFunc类型或者TilingParseFunc类型的函数，并使用下 列对应的接口进行注册。 KernelFunc类型定义如下： using KernelFunc = UINT32 (*)(KernelContext *context); TilingParseFunc类型定义如下： using TilingParseFunc = UINT32 (*)(TilingParseContext *context); | KernelFunc const tiling_parse_func<br>TilingParseFunc const tiling_parse_func | 返回算子的OpImplRegisterV2对象，该对象新增注册了TilingParse函数。 | 无 |
| InputsDataDependency | 设置算子计算依赖第几个输入tensor的值。 所谓的数据依赖，是指算子的计算不仅依赖于输入tensor的shape，还依赖输入tensor 的具体值。 | std::initializer_list<int32_t> inputs | 返回算子的OpImplRegisterV2 对象，该对象新增设置算子计算依赖第几个输入tensor 的值。 | 无 |
| InferOutDataTypeSameWithFirstInput | 注册一种datatype推导规则，该规则将算子第一个输入的datatype作为所有输出的 datatype。 | 无 | 返回算子的OpImplRegisterV2对象，该对象新增注册了算子datatype推导规则。 | ● 注册此规则，可以不用再注册自定义推导规则。若同时注册了InferDataType和 InferOutDataTypeByFirstInput，将使能最后注册的规则。 ● 若算子无输入或第一个输入datatype为未定义（DT_UNDEFINED），推导将报 错。 |
| GenSimplifiedKey | 注册算子的GenSimplifiedKey函数，以提供一个更加快速的二进制匹配key值。 用户需要为算子编写一个GenSimplifiedKey类型的函数，并使用该接口进行注册。 GenSimplifiedKey类型定义如下： using GenSimplifiedKeyKernelFunc = UINT32 (*)(TilingContext *, ge::char_t *); GenSimplifiedKey函数接受一个TilingContext类型参数和ge::char_t类型参数作为输 入，通过该输入算子可自定义simplified key生成逻辑。 | GenSimplifiedKeyKernelFunc gen_simplifiedkey_func | 返回算子的OpImplRegisterV2对象，该对象新增注册了生成二进制简化匹配key函数。 | 无 |
| OpExecuteFunc | 单个算子包含多kernel组合执行逻辑的场景下，算子可以通过该接口设置算子级的回 调函数，回调函数内实现多kernel的下发。该功能为预留特性，暂不支持。 | OpExecFunc op_execute_func | 返回算子的OpImplRegisterV2对象，该对象新增注册了算子级的回调函数。 | 无 |
| Op2StageExecuteFuncs | 单个算子包含多Kernel组合执行逻辑的场景下，算子可以通过该接口设置算子级的回 调函数，包含下发准备回调函数和下发回调函数，下发准备回调函数完成Kernel下发 使用到的参数的准备，下发回调函数内实现多Kernel的下发。本接口为内部关联接 口，开发者不会直接调用，暂时无需关注。 | OpExecPrepareFunc prepare_func, OpExecLaunchFunc launch_func | 返回算子的OpImplRegisterV2对象，该对象新增注册了算子级的回调函数。 | 无 |
| TilingInputsDataDependency | 标记Tiling计算时需要依赖算子第几个输入tensor的值，同时标记tiling计算支持执行的 位置。 | std::initializer_list<int32_t> inputs<br>std::initializer_list<int32_t> inputs, std::initializer_list<TilingPlacement> placements | 返回算子的OpImplRegisterV2对象，该对象新增注册了算子tiling值依赖输入的第 index个tensor值以及可执行的位置。 | 无 |
| HostInputs | 当算子输入中存在标量输入时，需要传入host侧地址。该接口用于标记算子的第几个 输入的地址是host侧地址。 | std::initializer_list<int32_t> inputs | 返回算子的OpImplRegisterV2对象，该对象新增注册了标记算子的第几个输入的地址 是host侧地址。 | 无 |
| CalcOpParam | 该接口用于GenerateTask阶段的资源计算和申请。 | OpCalcParamKernelFunc calc_op_param_func | 返回算子的OpImplRegisterV2对象本身，该对象新增注册了OpCalcParamKernelFunc 函数。 | 无 |
| GenerateTask | GenerateTask阶段具体Task的生成和处理。 | OpGenTaskKernelFunc gen_task_func | 返回算子的OpImplRegisterV2对象本身，该对象新增注册OpGenTaskKernelFunc函 数。 | 无 |
| CheckSupport | 注册一个“是否支持该算子”的判断函数。 | OP_CHECK_FUNC_V2 check_support_func | 返回算子的OpImplRegisterV2对象本身，该对象新增注册OP_CHECK_FUNC_V2函 数。 | 无 |
| OpSelectFormat | 注册一个格式选择函数，获取数据类型和数据格式，由算子自行决定支持情况。 | OP_CHECK_FUNC_V2 op_select_format_func | 返回算子的OpImplRegisterV2对象本身，该对象新增注册OP_CHECK_FUNC_V2函 数。 | 无 |
| OutputShapeDependOnCompute | 注册shape依赖于计算得到的输出列表。某些算子，比如NonZero（统计tensor中非零 值的个数），计算完成前无法得知算子输出的shape信息，算子计算完成后才能获取。 该类算子在原型定义时，需要使用OutputShapeDependOnCompute接口进行标识， 同时在算子核函数中将实际输出shape写入到出参中，便于框架侧基于该信息进行输出 内存的管理。 | std::initializer_list<int32_t> outputs | 返回算子的OpImplRegisterV2对象，该对象新增注册了shape依赖于计算得到的输出 列表。 | ● 只能用于标识算子输出。 2.17 OpInferDataTypeContextBuilder |
| OpInferDataTypeContextBuilder<br>~OpInferDataTypeContextBuilder | OpInferDataTypeContextBuilder类构造函数与析构函数。 | 无 | 无 | 无 |
| InputTensorDesc | 设置输入Tensor的描述信息，用于构造InferDataTypeContext的基类 ExtendedKernelContext中的ComputeNodeInfo信息。 | size_t index, ge::DataType dtype, ge::Format origin_format, ge::Format storage_format, const gert::ExpandDimsType &expand_dims_type = {} | OpInferDataTypeContextBuilder对象引用，用于链式调用。 | 在调用Build方法之前，必须调用该接口，否则构造出的InferDataTypeContext将包含 未定义数据。 |
| OutputTensorDesc | 设置输出Tensor描述信息，用于构造InferDataTypeContext的基类 ExtendedKernelContext中的ComputeNodeInfo信息。无需设置输出数据类型信息， 输出数据类型由算子根据输入数据类型计算推导得到。 | size_t index, ge::Format origin_format, ge::Format storage_format, const gert::ExpandDimsType &expand_dims_type = {} | OpInferDataTypeContextBuilder对象本身，用于链式调用。 | 在调用Build方法之前，必须调用该接口，否则构造出的InferDataTypeContext将包含 未定义数据。 |
| Build | 根据之前的设置，构建InferDataTypeContext，返回一个 ContextHolder<InferDataTypeContext>对象。 | 无 | 返回一个ContextHolder<InferDataTypeContext>对象。通过调用GetContext()方法可 获取InferDataTypeContext指针。 | ● 所有通过指针传入OpInferDataTypeContextBuilder的参数，其内存所有权归调用 者。调用者必须确保这些指针在ContextHolder对象的整个生命周期内有效。 ● ContextHolder 析构时会自动释放内部上下文资源。请勿手动释放GetContext()返 回的指针。 |
| OpInferShapeContextBuilder<br>~OpInferShapeContextBuilder | OpInferShapeContextBuilder构造与析构函数。 | 无 | 无 | 无 |
| OutputTensorDesc | 设置算子输出的Tensor描述信息，用于构造InferShapeContext的基类 ExtendedKernelContext中的ComputeNodeInfo等信息。 | size_t index, ge::DataType dtype, ge::Format origin_format, ge::Format storage_format, const gert::ExpandDimsType &expand_dims_type = {} | OpInferShapeContextBuilder对象本身，用于链式调用。 | 在调用Build方法之前，必须调用该接口，否则构造出的InferShapeContext将包含未定 义数据。 |
| InputTensors | 设置输入Tensor指针。Shape推导时，可通过该Builder类构造的InferShapeContext获 取相应的输入Tensor指针。对于数据依赖的算子，对应数据依赖的输入Tensor中的 TensorData需要设置为正确的Host地址；对于非数据依赖算子，Tensor的TensorData 需要设置为空指针。 | const std::vector<gert::Tensor *> &inputs | OpInferShapeContextBuilder对象本身，用于链式调用。 | 在调用Build方法之前，必须调用该接口，否则构造出的InferShapeContext将包含未定 义数据。 |
| Build | 根据前期的设置，构建InferShapeContext，返回一个 ContextHolder<InferShapeContext>对象。 | 无 | 返回一个ContextHolder<InferShapeContext>对象。通过调用GetContext()方法可获 取InferShapeContext指针。 | ● 所有通过指针传入OpInferShapeContextBuilder的参数，其内存所有权归调用者 所有；调用者必须确保这些指针在ContextHolder对象的整个生命周期内有效。 ● ContextHolder 析构时会自动释放内部上下文资源。请勿手动释放GetContext()返 回的指针。 |
| OpInferShapeRangeContextBuilder 构造函数与析构函数 | OpInferShapeRangeContextBuilder构造函数与析构函数。 | 无 | 无 | 无 |
| OutputTensorDesc | 设置算子输出的Tensor描述信息，用于构造InferShapeRangeContext的基类 ExtendedKernelContext中的ComputeNodeInfo信息。 | size_t index, ge::DataType dtype, ge::Format origin_format, ge::Format storage_format, const gert::ExpandDimsType &expand_dims_type = {} | OpInferShapeRangeContextBuilder对象本身，用于链式调用。 | 在调用Build方法之前，必须调用该接口，否则构造出的InferShapeRangeContext将包 含未定义数据。 |
| InputTensorsRange | 设置输入Tensor的Range指针，用于在Shape Range推导时，可通过该Builder类构造 的上下文InferShapeRangeContext获取相应的输入Tensor Range指针，即可以获得最 大Shape的Tensor和最小Shape的Tensor。 | const std::vector<gert::Range<gert::Tensor> *> &inputs | OpInferShapeRangeContextBuilder对象本身，用于链式调用。 | ● 在调用Build方法之前，必须调用该接口，否则构造出的InferShapeRangeContext 将包含未定义数据。 ● 通过指针传入的参数 (gert::Tensor *)，其内存所有权归调用者所有；调用者必须 确保指针在ContextHolder对象的生命周期内有效。 |
| Build | 根据之前的设置，构建InferShapeRangeContext，返回一个 ContextHolder<InferShapeRangeContext>对象。 | 无 | 返回一个ContextHolder<InferShapeRangeContext>对象。通过调用GetContext()方 法可获取InferShapeRangeContext指针。 | ● 所有通过指针传入的参数，其内存所有权归调用者所有；调用者必须确保这些指 针在ContextHolder对象的整个生命周期内有效。 ● ContextHolder 析构时会自动释放内部上下文资源。请勿手动释放GetContext()返 回的指针。 |
| OpKernelContextBuilder<br>~OpKernelContextBuilder | OpKernelContextBuilder构造与析构函数。 | 无 | 无 | 无 |
| InputTensorDesc | 设置Tensor描述信息，用于构造KernelContext的基类ExtendedKernelContext中的 ComputeNodeInfo等信息。 | size_t index, ge::DataType dtype, ge::Format origin_format, ge::Format storage_format, const gert::ExpandDimsType &expand_dims_type = {} | OpKernelContextBuilder对象引用，用于链式调用。 | 在调用Build方法之前，必须调用该接口，否则构造出的KernelContext将包含未定义数 据。 |
| OutputTensorDesc | 设置Tensor描述信息，用于构造KernelContext的基类ExtendedKernelContext中的 ComputeNodeInfo信息。 | size_t index, ge::DataType dtype, ge::Format origin_format, ge::Format storage_format, const gert::ExpandDimsType &expand_dims_type = {} | OpKernelContextBuilder对象引用，用于链式调用。 | 在调用Build方法之前，必须调用该接口，否则构造出的KernelContext将包含未定义数 据。 |
| Inputs | 设置Context的values的输入指针，values承载的类型为void*的指针数组。 | std::vector<void *> inputs | OpKernelContextBuilder对象本身，用于链式调用。 | 在调用Build方法之前，必须调用该接口，否则构造出的KernelContext将包含未定义数 据。 |
| Build | 根据之前的设置，构建KernelContext，返回一个ContextHolder<KernelContext>对 象。 | 无 | 返回一个ContextHolder<KernelContext>对象。通过调用GetContext()方法可获取 KernelContext指针。 | ● 所有通过指针传入的参数，其内存所有权归调用者所有；调用者必须确保这些指 针在ContextHolder对象的整个生命周期内有效。 ● ContextHolder 析构时会自动释放内部上下文资源。请勿手动释放GetContext() 返回的指针。 |
| OpTilingContextBuilder<br>~OpTilingContextBuilder | OpTilingContextBuilder构造与析构函数。 | 无 | 无 | 无 |
| CompileInfo | 设置算子的CompileInfo指针。 | const void *compile_info | OpTilingContextBuilder对象本身，用于链式调用。 | ● 在调用Build方法之前，必须调用该接口，否则构造出的TilingContext将包含未定 义数据。 ● 通过指针传入的参数（void*），其内存所有权归调用者所有；调用者必须确保指 针在ContextHolder对象的生命周期内有效。 |
| PlatformInfo | 设置PlatformInfo平台信息。 | const void *platform_info | OpTilingContextBuilder对象本身，用于链式调用。 | ● 在调用Build方法之前，必须调用本接口，否则构造出的TilingContext将包含未定 义数据。 ● 通过指针传入的参数（void*），其内存所有权归调用者所有；调用者必须确保指 针在ContextHolder对象的生命周期内有效。 |
| Deterministic | 设置是否开启确定性计算。 | int32_t deterministic | OpTilingContextBuilder对象本身，用于链式调用。 | ● 在调用Build方法之前，必须调用本接口，否则构造出的TilingContext将包含未定 义数据。 ● 通过指针传入的参数（void*），其内存所有权归调用者所有；调用者必须确保指 针在ContextHolder对象的生命周期内有效。 |
| TilingData | 设置算子的TilingData指针，用于算子Tiling计算时，向该指针中写入TilingData数 据。 | const gert::TilingData *tiling_data, gert::Chain::Deleter deleter = nullptr | OpTilingContextBuilder对象本身，用于链式调用。 | ● 在调用Build方法之前，必须设置TilingData或TilingDataSize，否则构造出的 TilingContext将包含未定义数据。 ● 通过指针传入的参数（void*），其内存所有权归调用者所有；调用者必须确保指 针在ContextHolder对象的生命周期内有效。 |
| TilingDataSize | 设置算子TilingData的大小，设置该大小后，会申请相应大小的内存用于存储算子的 TilingData。相较于TilingData，调用此接口时生成的TilingData指针所有权归属 ContextHolder，调用者无需关注TilingData的生命周期。 注意该接口与TilingData互斥，如果同时调用TilingDataSize和TilingData接口，后调 用的接口会覆盖前一次调用的结果，以最新的为准。 | size_t tiling_data_size | TilingContextBuilder对象用于链式调用。 | 在调用Build方法之前，必须设置TilingData或TilingDataSize，否则构造出的 TilingContext将包含未定义数据。 |
| Workspace | 设置Workspace内存指针，可以传多块Workspace地址。 | const gert::ContinuousVector *workspace | OpTilingContextBuilder对象本身，用于链式调用。 | ● 在调用Build方法之前，必须调用该接口，否则构造出的TilingContext将包含未定 义数据。 ● 通过指针传入的参数（void*），其内存所有权归调用者所有；调用者必须确保指 针在ContextHolder对象的生命周期内有效。 |
| InputTensors | 设置输入Tensor指针，用于在Tiling计算时，可通过该Builder类构造的上下文 TilingContext获取相应的输入Tensor指针。 | const std::vector<gert::Tensor *> &inputs | OpTilingContextBuilder对象本身，用于链式调用。 | ● 在调用Build方法之前，必须设置InputTensors，否则构造出的TilingContext将包 含未定义数据。 ● 通过指针传入的参数（void*），其内存所有权归调用者所有；调用者必须确保指 针在ContextHolder对象的生命周期内有效。 |
| OutputTensors | 设置输出Tensor 。 | const std::vector<gert::Tensor *> &outputs | OpTilingContextBuilder对象本身，用于链式调用。 | ● 在调用Build方法之前，必须设置OutputTensors，否则构造出的TilingContext将 包含未定义数据。 ● 通过指针传入的参数（void*），其内存所有权归调用者所有；调用者必须确保指 针在ContextHolder对象的生命周期内有效。 |
| Build | 根据之前的设置，构建TilingContext，返回一个ContextHolder<TilingContext>对象。 | 无 | 返回一个ContextHolder<TilingContext>对象。通过调用GetContext()方法可获取 TilingContext指针。 | ● 所有通过指针传入的参数，其内存所有权归调用者所有；调用者必须确保这些指 针在ContextHolder对象的整个生命周期内有效。 ● ContextHolder 析构时会自动释放内部上下文资源。请勿手动释放GetContext()返 回的指针。 |
| OpTilingParseContextBuilder<br>~OpTilingParseContextBuilder | OpTilingParseContextBuilder构造与析构函数。 | 无 | 无 | 无 |
| InputTensorDesc | 设置Tensor描述信息，用于构造TilingParseContext的基类ExtendedKernelContext中 的ComputeNodeInfo等信息。 | size_t index, ge::DataType dtype, ge::Format origin_format, ge::Format storage_format, const gert::ExpandDimsType &expand_dims_type = {} | OpTilingParseContextBuilder对象本身，用于链式调用。 | 在调用Build方法之前，必须调用InputTensorDesc设置Tensor描述信息，否则构造出的 TilingParserContext将包含未定义数据。 |
| OutputTensorDesc | 设置输出Tensor描述信息，用于构造TilingParseContext的基类 ExtendedKernelContext中的ComputeNodeInfo等信息。 | size_t index, ge::DataType dtype, ge::Format origin_format, ge::Format storage_format, const gert::ExpandDimsType &expand_dims_type = {} | OpTilingParseContextBuilder对象本身，用于链式调用。 | 在调用Build方法之前，必须调用该接口，否则构造出的TilingParserContext将包含未 定义数据。 |
| CompiledJson | 设置算子的CompiledJson指针，json格式文件指针。 | const ge::char_t *compiled_json | OpTilingParseContextBuilder对象本身，用于链式调用。 | 通过指针传入的参数（ge::char_t *），其内存所有权归调用者所有；调用者必须确保 指针在ContextHolder对象的生命周期内有效。 |
| CompiledInfo | 设置算子的CompiledInfo指针，用于存储TilingParse的结果即CompileInfo信息。 | const void *compile_info | OpTilingParseContextBuilder对象本身，用于链式调用。 | 通过指针传入的参数（void*），其内存所有权归调用者所有；调用者必须确保指针在 ContextHolder对象的生命周期内有效。 |
| PlatformInfo | 设置算子的PlatFormInfo指针，用于构造TilingParseContext的PlatformInfo字段。 | const void *platform_info | OpTilingParseContextBuilder对象本身，用于链式调用。 | 通过指针传入的参数（void*），其内存所有权归调用者所有；调用者必须确保指针在 ContextHolder对象的生命周期内有效。 |
| Build | 根据之前的设置，构建TilingParseContext，返回一个 ContextHolder<TilingParseContext>对象。 | 无 | 返回一个ContextHolder<TilingParseContext>对象，通过其GetContext()方法可获取 TilingParseContext指针。 | ● 所有通过指针传入的参数，其内存所有权归调用者所有；调用者必须确保这些指 针在ContextHolder对象的整个生命周期内有效。 ● ContextHolder 析构时会自动释放内部上下文资源。请勿手动释放GetContext()返 回的指针。 |
| Range 构造函数 | Range构造函数，对应如下3种构造方法： ● 可以默认构造一个上下界为nullptr的range实例; ● 也可以构造一个通过指定上下界的range实例; ● 还可以只传入一个任意类型的指针构造一个上下界相同的range实例。 | T *min, T* max<br>min<br>max<br>T *same_ele<br>same_ele | 返回用户指定构造的range对象。 | 无 |
| operator== | 判断与另外一个range对象是否相等，如果两个range的上下界的地址相同，或者上下 界的值相同，这两个对象相等。 | const Range<T>&rht | true：相等；false：不相等。 | 无 |
| SetMin | 设置最小的T对象指针。 | T *min | 无 | 无 |
| SetMax | 设置最大的T对象指针。 | T *max | 无 | 无 |
| GetMin | 获取最小的T对象指针。 | 无 | 返回最小的T对象指针。 | 无 |
| GetMax | 获取最大的T对象指针。 | 无 | 返回最大的T对象指针。 | 无 |
| RuntimeAttrs<br>operator= | RuntimeAttrs类的构造函数。 | const RuntimeAttrs &<br>RuntimeAttrs && | 无 | POD类型，当前不允许通过调用构造函数显式构造，可通过显式申请内存构造。 |
| GetAttrPointer | 获取指定索引的算子属性，返回指向此属性的指针。 | size_t index | 指向属性的指针。 | 无 |
| GetInt | 获取int类型的属性值。 | const size_t index | 指向属性值的指针。 | 无 |
| GetListInt | 获取list int类型的属性值。 | const size_t index | 指向属性值的指针。 关于TypedContinuousVector类型的定义，请参见2.37 TypedContinuousVector。 | 无 |
| GetListListInt | 获取ContinuousVectorVector *类型的属性值，即二维数组且每个元素类型为int。 | const size_t index | 指向属性值的指针。 关于ContinuousVectorVector类型的定义，请参见2.5 ContinuousVectorVector。 | 无 |
| GetStr | 获取string类型的属性值。 | const size_t index | 指向属性值的指针。 | 无 |
| GetTensor | 获取tensor类型的属性值。 | const size_t index | 指向属性值的指针。 | 无 |
| GetFloat | 获取float类型的属性值。 | const size_t index | 指向属性值的指针。 | 无 |
| GetBool | 获取bool类型的属性值。 | const size_t index | 指向属性值的指针。 | 无 |
| GetListFloat | 获取list_float32类型的属性值。 | const size_t index | 指向属性值的指针。 | 无 |
| GetListListFloat | 获取ContinuousVectorVector *类型的属性值，即二维数组且每个元素类型为float。 | const size_t index | 指向属性值的指针。 | 无 |
| GetAttrNum | 获取属性的数量。 | 无 | 属性的数量。 | 无 |
| Shape 构造函数 | Shape构造函数。 | 0<br>{8,3,224,224}<br>const std::initializer_list<int64_t> &args<br>const Shape &other | 生成一个初始化的Shape对象。 | 无 |
| operator== | 判断与另外一个shape对象是否相等，如果两个shape的dim num相等，并且dim num 内每个dim的值都相等，则认为两个shape相等。 | const Shape &rht | true：相等；false：不相等。 | 无 |
| operator!= | 判断与另一个Shape对象是否不等。 | const Shape &rht | true：不相等；false：相等。 | 无 |
| operator[] | 获取指定index轴的dim值。 | const size_t idx | ● const int64_t &operator[](const size_t idx) const ：dim值，在 idx>=kMaxDimNum时，行为未定义。 ● int64_t &operator[](const size_t idx) ：dim值，在idx>=kMaxDimNum时，行为 未定义。 | 调用者需要保证index合法，即idx<kMaxDimNum。 |
| GetShapeSize | 获取Shape中所有维度大小的累乘结果。 | 无 | 无 | 无 |
| IsScalar | 判断本shape是否为标量，所谓标量，是指GetDimNum()为0。 | 无 | true/false。 | 无 |
| SetScalar | 设置shape为标量。 | 无 | 无 | 无 |
| GetDimNum | 获取Shape的维度个数。 | 无 | Shape的维度个数。 | 无 |
| SetDimNum | 设置Shape的维度个数。 | const size_t dim_num | 无 | 无 |
| GetDim | 获取对应idx轴的dim值。 | const size_t idx | dim值，在idx>=kMaxDimNum时，返回`kInvalidDimValue`。 | 调用者需要保证index合法，即idx<kMaxDimNum。 |
| SetDim | 设置某一个轴的维度值。 | size_t idx, const int64_t dim_value | 无 | 调用者需要保证index合法。 |
| AppendDim | 向后扩展一个dim值，如果扩展的dim数量超出Shape的最大限制，那么本函数不做任 何事情。 | const int64_t value | this引用。 | 无 |
| StorageFormat | 构造一个格式，格式包括原始格式、运行时格式、补维规则。 | const ge::Format origin_format, const ge::Format storage_format, const ExpandDimsType &expand_dims_type | 返回一个指定了origin_format、storage_format和expand_dims_type的 StorageFormat对象。 | 无 |
| GetOriginFormat | 获取原始format。 | 无 | 原始format。 | 无 |
| SetOriginFormat | 设置原始format。 | const ge::Format origin_format | 无 | 无 |
| GetStorageFormat | 获取运行时format。 | 无 | 运行时format。 | 无 |
| SetStorageFormat | 设置运行时format。 | const ge::Format storage_format | 无 | 无 |
| GetExpandDimsType | 获取补维规则。 | 无 | 补维规则。 | 无 |
| SetExpandDimsType | 设置补维规则。 | const ExpandDimsType &expand_dims_type | 无 | 无 |
| MutableExpandDimsType | 获取可写的补维规则。 | 无 | 补维规则引用。 | 无 |
| operator== | 判断格式是否相同。 | const StorageFormat &other | true代表格式相同，false代表格式不相同。 | 无 |
| operator!= | 判断格式是否不相同。 | const StorageFormat &other | true代表格式不相同，false代表格式相同。 | 无 |
| StorageShape | 构造一个运行时shape实例。 | const std::initializer_list<int64_t> &origin_shape, const std::initializer_list<int64_t> &storage_shape | 返回一个初始化后StorageShape对象。 | 无 |
| GetOriginShape | 获取原始shape。 | 无 | 原始shape。 | 无 |
| GetStorageShape | 获取运行时shape。 | 无 | 运行时shape。 | 无 |
| GetShape | 获取原始shape。 | 无 | 原始shape。 | 无 |
| MutableOriginShape | 获取可写的原始shape。 | 无 | 可写的原始shape。 | 无 |
| MutableStorageShape | 获取可写的运行时shape。 | 无 | 可写的运行时shape。 | 无 |
| MutableShape | 获取可写的原始shape。 | 无 | 可写的原始shape。 | 无 |
| operator== | 判断shape是否相等。 | const StorageShape &other | true：相等；false：不相等。 | 无 |
| operator!= | 判断shape是否不相等。 | const StorageShape &other | true：不相等；false：相等。 | 无 |
| Stride 构造函数 | Stride构造函数。 | 0<br>{18,9,3,1}<br>const std::initializer_list<int64_t> &args<br>const Stride &other | 生成一个初始化的Stride对象。 | 无 |
| operator== | 判断与另外一个Stride对象是否相等，如果两个Stride的维度数量相等，并且每个维度 的步长的值都相等，则认为两个Stride对象相等。 | const Stride &rht | true：相等；false：不相等。 | 无 |
| operator!= | 判断与另一个Stride对象是否不等。 | const Stride &rht | true：不相等；false：相等。 | 无 |
| operator[] | 获取指定idx轴的步长值。 | const size_t idx | ● const int64_t &operator[](const size_t idx) const ：步长值，在 idx>=kMaxDimNum时，行为未定义。 ● int64_t &operator[](const size_t idx) ：dim值，在idx>=kMaxDimNum时，行为 未定义。 | 调用者需要保证index合法，即idx<kMaxDimNum。 |
| GetDimNum | 获取Stride对象的维度个数。 | 无 | Stride对象的维度个数。 | 无 |
| SetDimNum | 设置Stride对象的维度个数。 | const size_t dim_num | 无 | 无 |
| GetStride | 获取对应idx轴的步长值。 | const size_t idx | 步长值，在idx>=kMaxDimNum时，返回`kInvalidStrideValue`。 | 调用者需要保证idx合法，即idx<kMaxDimNum。 |
| SetStride | 设置指定idx轴的步长值。 | size_t idx, const int64_t stride | 无 | 调用者需要保证index合法。 |
| AppendStride | 向后扩展一个步长值，如果扩展的步长数量超出Stride的最大限制，那么本函数不做任 何事情。 | const int64_t value | this引用。 | 无 |
| 构造及析构函数 | 构造一个TensorData。 构造方式1：指定了tensor数据的地址以及用于管理tensor数据的函数manager。 构造方式2：指定了tensor数据的地址、用于管理tensor数据的函数manager、tensor 数据所占内存大小、tensor数据所在的位置（host、device）。 构造方式3：移动构造形式。 注意：若manager为nullptr，则认为addr就是tensor的数据地址。否则，tensor数据 的地址由manager给出。 | TensorAddress addr = nullptr, const TensorAddrManager manager = nullptr<br>TensorAddress addr, const TensorAddrManager manager, size_t size, TensorPlacement placement<br>TensorData &&other<br>const TensorData & | 初始化后的TensorData对象。 | 无 |
| operator= | 禁用拷贝赋值函数。 使用移动赋值函数。 | const TensorData &other<br>TensorData &&other | 返回一个持有other对象资源的新TensorData对象。 | 无 |
| GetAddr | 获取tensor数据地址。若存在manager函数，则由manager函数给出地址。 | 无 | tensor地址。 | 无 |
| GetSize | 获取tensor数据的内存大小。 | 无 | tensor所占内存大小，单位为字节。 | 无 |
| SetSize | 设置tensor数据的内存大小。 | const size_t size | 无 | 无 |
| GetPlacement | 获取tensor的placement，tensor数据所在的设备位置。 | 无 | tensor的placement。关于TensorPlacement类型的定义，请参见2.38 TensorPlacement。 | 无 |
| SetPlacement | 设置tensor的placement。 | const TensorPlacement placement | 无 | 无 |
| Free | 释放Tensor。 | 无 | 成功时返回：ge::GRAPH_SUCCESS，失败时返回manager函数返回的状态码。 关于ge::graphStatus类型的定义，请参见3.37 ge::graphStatus。 | 无 |
| SetAddr | 设置tensor地址。 | const ConstTensorAddressPtr addr, TensorAddrManager manager | 成功时返回ge::GRAPH_SUCCESS；失败时返回manager管理函数中定义的错误码。 | 无 |
| IsSharedWith | 判断当前TensorData对象与另一个对象是否共享一块内存以及使用同一个内存管理函 数。 | const TensorData &other | true代表两个对象共享一块内存以及使用同一个内存管理函数，false反之。 | 无 |
| ShareFrom | 使当前的TensorData对象共享另一个对象的内存以及内存管理函数。 | const TensorData &other | 成功时返回ge::GRAPH_SUCCESS。 | 无 |
| Release | 释放对TensorAddress的所有权，本接口调用后，本对象不再管理TensorAddress，而 且TensorAddress并没有被释放，因此调用者负责通过manager释放TensorAddress。 | TensorAddrManager &manager | 本对象持有的TensorAddress指针，若本对象不持有任何指针，则返回nullptr。 | 无 |
| Tensor | 用于构造指定的Tensor对象。Tensor类用来描述一个tensor对象的信息以及行为，包 含：shape信息、format信息、datatype信息以及tensor数据内容tensordata。 | const StorageShape &storage_shape, const StorageFormat &storage_format, const TensorPlacement placement, const ge::DataType data_type, TensorAddress addr<br>const StorageShape &storage_shape, const StorageFormat &storage_format, ge::DataType data_type<br>const StorageShape &storage_shape, const StorageFormat &storage_format, const TensorPlacement placement, const ge::DataType data_type, TensorAddress addr, TensorAddrManager manager | 返回一个初始化的Tensor对象。 | Tensor中的成员（format、shape等）的值均需要显式设置，否则均为未定义值。 |
| GetShapeSize | 获取当前Tensor运行时的shape大小，即此Tensor中包含的元素的数量。 | 无 | 返回执行时shape的大小。 | 无 |
| GetData | 获取Tensor的数据地址。 | 无 | 数据地址。 | 无 |
| SetData | 设置Tensor的数据。 | TensorData &&data | 无 | 无 |
| GetAddr | 获取Tensor的数据地址。 | 无 | 返回数据地址。 | 无 |
| GetSize | 获取Tensor数据的内存大小。 | 无 | 内存大小，单位是字节。 | 无 |
| SetSize | 设置Tensor的内存大小。 | const size_t size | 无 | 无 |
| GetDataType | 获取Tensor的数据类型。 | 无 | 返回Tensor中的数据类型。 关于ge::DataType的定义，请参见3.38 DataType。 | 无 |
| SetDataType | 设置Tensor的数据类型。 | const ge::DataType data_type | 无 | 无 |
| CreateFollowing | 创建一个指定数据类型以及大小的Tensor，其数据在Tensor对象后连续排布。 | const int64_t shape_size, const ge::DataType dt, size_t &total_size<br>const ge::DataType dt, const size_t tensor_size, size_t &total_size | 创建的Tensor指针。 | 无 |
| GetStorageShape | 获取运行时Tensor的StorageShape，此shape对象为只读。StorageShape和 Originshape的区别如下：Originshape是Tensor最初创建时的形状，StorageShape是 保存Tensor数据的底层存储的形状。运行时为了适配底层硬件，Tensor的 StorageShape和其Originshape可能会有所不同。 | 无 | 只读的运行时shape引用。 | 无 |
| MutableStorageShape | 获取运行时Tensor的shape，此shape对象是可变的。 | 无 | 运行时shape的引用。 | 无 |
| GetOriginShape | 获取Tensor的原始shape。 | 无 | 只读的原始shape引用。 关于Shape类型的定义，请参见2.25 Shape。 | 无 |
| MutableOriginShape | 获取Tensor的原始shape。 | 无 | 原始shape引用。 关于Shape类型的定义，请参见2.25 Shape。 | 无 |
| GetShape | 获取Tensor的shape，包含运行时和原始shape。 | 无 | ● const StorageShape &GetShape() const ：返回只读的shape引用。 ● StorageShape &GetShape() ：返回shape引用。 关于StorageShape类型的定义，请参见2.27 StorageShape。 | 无 |
| GetStorageFormat | 获取运行时Tensor的format。 | 无 | 返回运行时format。 关于ge::Format类型的定义，请参见3.39 Format。 | 无 |
| SetStorageFormat | 设置运行时Tensor的format。 | const ge::Format storage_format | 无 | 无 |
| GetOriginFormat | 获取Tensor的原始format。 | 无 | 原始format。 关于ge::Format类型的定义，请参见3.39 Format。 | 无 |
| SetOriginFormat | 设置Tensor的原始format。 | const ge::Format origin_format | 无 | 无 |
| GetFormat | 获取Tensor的format，包含运行时format和原始format，返回的format对象都是只读 的。 | 无 | 只读的format引用。 关于StorageFormat类型的定义，请参见2.26 StorageFormat。 | 无 |
| MutableFormat | 获取Tensor的format，包含运行时format和原始format。 | 无 | format引用。 关于StorageFormat类型的定义，请参见2.26 StorageFormat。 | 无 |
| GetExpandDimsType | 获取shape的补维规则。 | 无 | 返回shape的补维规则。 关于ExpandDimsType类型的定义，请参见2.7 ExpandDimsType。 | 无 |
| SetExpandDimsType | 设置shape的补维规则。 | const ExpandDimsType &expand_dims_type | 无 | 无 |
| GetPlacement | 获取tensor的placement。 | 无 | 返回tensor的placement。 关于TensorPlacement类型的定义，请参见2.38 TensorPlacement。 | 无 |
| SetPlacement | 设置tensor的placement。 | const TensorPlacement placement | 无 | 无 |
| GetTensorData | 获取tensor中的数据，返回只读的TensorData类型对象。 | 无 | 只读的tensor data引用。 关于TensorData类型的定义，请参见2.31 TensorData。 | 无 |
| MutableTensorData | 获取tensor中的数据。 | 无 | 可写的tensor data引用。 关于TensorData类型的定义，请参见2.31 TensorData。 | 无 |
| GetVersion | 获取Tensor中的版本。kTensorV1：不携带view和offset信息，kTensorV2：携带view 和offset信息 说 明 该接口为预留接口，为后续的功能做保留，当前版本暂不支持。 | 无 | 获取Tensor的version。 关于TensorVersion类型的定义，请参见2.39 TensorVersion。 | 无 |
| TensorV2 | 用于构造指定的Tensor对象。TensorV2类用来描述一个Tensor对象的信息以及行为， 包含：形状、数据格式、数据类型、步长、偏移以及tensor数据内容tensordata。 | const StorageShape &storage_shape, const StorageFormat &storage_format, const TensorPlacement placement, const ge::DataType data_type, TensorAddress addr<br>const StorageShape &storage_shape, const StorageFormat &storage_format, ge::DataType data_type<br>const StorageShape &storage_shape, const StorageFormat &storage_format, const TensorPlacement placement, const ge::DataType data_type, TensorAddress addr, TensorAddrManager manager<br>const StorageShape &storage_shape, const StorageFormat &storage_format, const TensorPlacement placement, const ge::DataType data_type, TensorAddress addr, TensorAddrManager manager, const Stride &stride, const int64_t offset | 返回一个初始化的Tensor对象。 | Tensor中的成员（format、shape、stride、offset等）的值均需要显式设置，否则均 为未定义值。 TensorV2类不支持入图场景。 TensorV2类型指针转换为Tensor类型指针后可调用Tensor的成员函数。 Tensor类型指针转换为TensorV2类型指针前需要通过GetVersion()获取版本号，只有 kTensorV2才能进行转换。 |
| GetShapeSize | 获取当前Tensor运行时的形状大小，即此Tensor中包含的元素的数量。 | 无 | 返回执行时形状的大小。 | 无 |
| GetData | 获取Tensor的数据地址。 | 无 | 数据地址。 | 无 |
| SetData | 设置Tensor的数据。 | TensorData &&data | 无 | 无 |
| GetAddr | 获取Tensor的数据地址。 | 无 | 返回数据地址。 | 无 |
| GetSize | 获取Tensor数据的内存大小。 | 无 | 内存大小，单位是字节。 | 无 |
| SetSize | 设置Tensor的内存大小。 | const size_t size | 无 | 无 |
| GetDataType | 获取Tensor的数据类型。 | 无 | 返回Tensor中的数据类型。 关于ge::DataType的定义，请参见3.38 DataType。 | 无 |
| SetDataType | 设置Tensor的数据类型。 | const ge::DataType data_type | 无 | 无 |
| CreateFollowing | 创建一个指定数据类型以及大小的Tensor，其数据在TensorV2对象后连续排布。 | const int64_t shape_size, const ge::DataType dt, size_t &total_size<br>const ge::DataType dt, const size_t tensor_size, size_t &total_size | 创建的Tensor指针。 | 无 |
| GetStorageShape | 获取运行时Tensor的StorageShape，此Shape对象为只读。StorageShape和 Originshape的区别如下：Originshape是Tensor最初创建时的形状，StorageShape是 保存Tensor数据的底层存储的形状。运行时为了适配底层硬件，Tensor的 StorageShape和其Originshape可能会有所不同。 | 无 | 只读的运行时shape引用。 | 无 |
| MutableStorageShape | 获取运行时Tensor的形状，此Shape对象是可变的。 | 无 | 运行时shape的引用。 | 无 |
| GetOriginShape | 获取Tensor的原始Shape。 | 无 | 只读的原始Shape引用。 关于Shape类型的定义，请参见2.25 Shape。 | 无 |
| MutableOriginShape | 获取Tensor的原始shape。 | 无 | 原始Shape引用。 关于Shape类型的定义，请参见2.25 Shape。 | 无 |
| GetShape | 获取Tensor的Shape，包含运行时和原始Shape。 | 无 | ● const StorageShape &GetShape() const ：返回只读的Shape引用。 ● StorageShape &GetShape() ：返回Shape引用。 ● 关于StorageShape类型的定义，请参见2.27 StorageShape。 | 无 |
| GetStorageFormat | 获取运行时Tensor的数据格式。 | 无 | 返回运行时数据格式。 关于ge::Format类型的定义，请参见3.39 Format。 | 无 |
| SetStorageFormat | 设置运行时Tensor的数据格式。 | const ge::Format storage_format | 无 | 无 |
| GetOriginFormat | 获取Tensor的原始数据格式。 | 无 | 原始数据格式。 关于ge::Format类型的定义，请参见3.39 Format。 | 无 |
| SetOriginFormat | 设置Tensor的原始数据格式。 | const ge::Format origin_format | 无 | 无 |
| GetFormat | 获取Tensor的数据格式，包含运行时数据格式和原始数据格式，返回的Format对象都 是只读的。 | 无 | 只读的Format引用。 关于StorageFormat类型的定义，请参见2.26 StorageFormat。 | 无 |
| MutableFormat | 获取Tensor的数据格式，包含运行时数据格式和原始数据格式。 | 无 | Format引用。 关于StorageFormat类型的定义，请参见2.26 StorageFormat。 | 无 |
| GetExpandDimsType | 获取形状的补维规则。 | 无 | 返回形状的补维规则。 关于ExpandDimsType类型的定义，请参见2.7 ExpandDimsType。 | 无 |
| SetExpandDimsType | 设置形状的补维规则。 | const ExpandDimsType &expand_dims_type | 无 | 无 |
| GetPlacement | 获取Tensor的placement。 | 无 | 返回tensor的placement。 关于TensorPlacement类型的定义，请参见2.38 TensorPlacement。 | 无 |
| SetPlacement | 设置Tensor的placement。 | const TensorPlacement placement | 无 | 无 |
| GetTensorData | 获取Tensor中的数据，返回只读的TensorData类型对象。 | 无 | 只读的tensor data引用。 关于TensorData类型的定义，请参见2.31 TensorData。 | 无 |
| MutableTensorData | 获取Tensor中的数据。 | 无 | 可写的tensor data引用。 关于TensorData类型的定义，请参见2.31 TensorData。 | 无 |
| GetVersion | 获取Tensor中的version。 | 无 | 获取Tensor的version。 关于TensorVersion类型的定义，请参见2.39 TensorVersion。 | 无 |
| GetStride | 获取Tensor中的stride。 | 无 | 只读的Tensor Stride引用。关于Stride类型的定义，请参见2.29 Stride。 | 无 |
| GetOffset | 获取Tensor中的offset。 | 无 | Tensor中的offset。 | 无 |
| MutableStride | 获取Tensor中的Stride引用，该Stride可修改。 | 无 | 可写的Tensor Stride引用。 关于Stride类型的定义，请参见2.29 Stride。 | 无 |
| SetOffset | 设置Tensor中的offset。 | const int64_t offset | 无 | 无 |
| GetInputShape | 根据算子输入索引获取对应的输入shape指针。这里的输入索引是指算子实例化后实际 的索引，不是原型定义中的索引。 | const size_t index | 指定的输入shape指针，输入shape中包含了原始shape与运行时shape信息。关于 StorageShape类型的定义，请参见2.27 StorageShape。 当输入index非法时返回空指针。 | 无 |
| GetInputTensor | 根据算子输入索引获取对应的输入tensor指针。这里的输入索引是指算子实例化后实 际的索引，不是原型定义中的索引。 | const size_t index | 指定的输入tensor指针，当输入index非法时返回空指针。 关于Tensor类型的定义，请参见2.33 Tensor。 | 仅在设置数据依赖时可以获取tensor的数据地址。如果输入没有被设置为数据依赖， 调用此接口获取tensor时，只能在tensor中获取到正确的shape、format、datatype信 息，无法获取到真实的tensor数据地址（获取到的地址为nullptr）。 |
| GetOptionalInputTensor | 根据算子原型定义中的输入索引获取对应的可选输入tensor指针。 | const size_t ir_index | 指定ir_index的输入tensor指针，当输入ir_index非法或该INPUT没有实例化时，返回空 指针。 关于Tensor类型的定义，请参见2.33 Tensor。 | 仅在设置数据依赖时可以获取tensor的数据地址。如果输入没有被设置为数据依赖， 调用此接口获取tensor时，只能在tensor中获取到正确的shape、format、datatype信 息，无法获取到真实的tensor数据地址（获取到的地址为nullptr）。 |
| GetDynamicInputTensor | 根据算子原型定义中的输入索引获取对应的动态输入Tensor指针。 | const size_t ir_index, const size_t relative_index | 指定的输入tensor指针，ir_index或relative_index非法时，返回空指针。 关于Tensor类型的定义，请参见2.33 Tensor。 | 仅在设置数据依赖时可以获取tensor的数据地址。如果输入没有被设置为数据依赖， 调用此接口获取tensor时，只能在tensor中获取到正确的shape、format、datatype信 息，无法获取到真实的tensor数据地址（获取到的地址为nullptr）。 |
| GetRequiredInputTensor | 根据算子原型定义中的输入索引获取对应的必选输入tensor指针。 | const size_t ir_index | 指定的输入tensor指针，当输入ir_index非法时，返回空指针。 关于Tensor类型的定义，请参见2.33 Tensor。 | 仅在设置数据依赖时可以获取tensor的数据地址。如果输入没有被设置为数据依赖， 调用此接口获取tensor时，只能在tensor中获取到正确的shape、format、datatype信 息，无法获取到真实的tensor数据地址（获取到的地址为nullptr）。 |
| GetOptionalInputShape | 根据算子原型定义中的输入索引获取对应的可选输入shape指针。 | const size_t ir_index | 指定的输入shape指针，shape中包含了原始shape与运行时shape。关于 StorageShape类型的定义，请参见2.27 StorageShape。 当输入ir_index非法，或该INPUT没有实例化时，返回空指针。 | 无 |
| GetDynamicInputShape | 根据算子原型定义中的输入索引获取对应的动态输入shape指针。 | const size_t ir_index, const size_t relative_index | 指定的输入shape指针，shape中包含了原始shape与运行时shape。关于 StorageShape类型的定义，请参见2.27 StorageShape。 当输入ir_index或relative_index非法时，返回空指针。 | 无 |
| GetRequiredInputShape | 根据算子原型定义中的输入索引获取对应的必选输入shape指针。 | const size_t ir_index | 指定的输入shape指针，shape中包含了原始shape与运行时shape。关于 StorageShape类型的定义，请参见2.27 StorageShape。 当输入ir_index非法时，返回空指针。 | 无 |
| GetOutputShape | 根据算子输出索引获取对应的输出shape指针。这里的输出索引是指算子实例化后实际 的索引，不是原型定义中的索引。 | size_t index | 指定的输出shape指针，index非法时，返回空指针。 关于StorageShape类型的定义，请参见2.27 StorageShape。 | 无 |
| SetTilingKey | 设置TilingKey。 不同的kernel实现分支可以通过TilingKey来标识，host侧设置TilingKey后，可以选择 对应的分支。例如，一个算子在不同的shape下，有不同的算法逻辑，kernel侧可以通 过TilingKey来选择不同的算法逻辑，在host侧Tiling算法也有差异，host/kernel侧通过 相同的TilingKey进行关联。 | const uint64_t tiling_key | 成功时返回“ge::GRAPH_SUCCESS”。 关于graphStatus定义，请参见3.37 ge::graphStatus。 | tiling_key的取值范围在uint64_t数据类型范围内，但不可以取值为UINT64_MAX。 |
| GetTilingKey | 获取tiling key。 | 无 | 返回tiling key。 | 无 |
| SetBlockDim | 设置blockDim，即参与计算的Vector或者Cube核数。 | const uint32_t block_dim | 设置成功时返回“ge::GRAPH_SUCCESS”。 关于graphStatus的定义，请参见3.37 ge::graphStatus。 | 无 |
| GetBlockDim | 获取blockDim，即参与计算的Vector或者Cube核数。blockDim的详细概念和设置方 式请参考2.35.13 SetBlockDim。 | 无 | 返回blockDim。 | 无 |
| SetAicpuBlockDim | 设置可以调度的AI CPU核数。 在使用HCCL高阶API的BatchWrite接口时，可以通过合理设置AI CPU核数获得更好的 性能。 BatchWrite接口请参考《Ascend C算子开发指南》中的“API参考 > Ascend C API > 高阶API > HCCL通信类”章节。 | uint32_t block_dim | 设置成功时返回“ge::GRAPH_SUCCESS”。 关于graphStatus的定义，请参见3.37 ge::graphStatus。 | 无 |
| GetAicpuBlockDim | 获取用户设置的可以调度的AI CPU核数。设置方式请参考2.35.15 SetAicpuBlockDim。 | 无 | 用户设置的可以调度的AI CPU核数。 | 无 |
| SetTilingCond | 设置tiling cond。tiling cond是一个整型值，用于选择算子实际使用的Tiling实现。 | int32_t tiling_cond | 设置成功时返回“ge::GRAPH_SUCCESS”。 关于graphStatus的定义，请参见3.37 ge::graphStatus。 | 无 |
| GetTilingCond | 获取GetTilingCond中设置的tiling cond。 | 无 | 若返回值大于等于0，代表此tiling cond为有效的tiling cond。 若返回值为-1，代表此tiling cond为无效的tiling cond。 | 无 |
| SetNeedAtomic | 用于设置是否需要框架来完成atomic clean操作，保证在算子kernel执行前，输出内存 已经被初始化。 atomic clean是指在算子执行前对GM（Global Memory）上输出内存进行初始化的过 程，以确保累加、求最大值和求最小值等操作的正确性。 ● 累加场景：在执行累加操作前，需要将全局内存中的相关值清零。 ● 求最大值：在执行求最大值操作前，需要将全局内存中的相关值初始化为对应数 据类型的最小值。 ● 求最小值：在执行求最小值操作前，需要将全局内存中的相关值初始化为对应数 据类型的最大值。 算子可以选择自行执行初始化操作，或者通过设置此接口让框架通过自动插入清零算 子等方式来完成初始化操作。使用框架进行初始化可以利用框架的优化能力，例如在 图模式下集中分配清零地址，从而提高资源管理和分配的效率。 SetNeedAtomic和InitValue接口配合使用，通过InitValue接口来配置初始化哪些输 出和具体的初始化值。InitValue接口请参考《Ascend C算子开发指南》中的“API参 考 > Ascend C API > Host API”章节。 | const bool atomic | 设置成功时返回“ge::GRAPH_SUCCESS”。 关于graphStatus的定义，请参见3.37 ge::graphStatus。 | SetNeedAtomic和InitValue接口配合使用，否则会出现初始化不生效的情况。 |
| NeedAtomic | 获取是否需要atomic clean的标识值。 | 无 | ● true ：代表需要做atomic clean。 ● false ：代表不需要做atomic clean。 | 无 |
| GetTilingData | 获取有类型的tiling data指针。 | 无 | tiling data指针，失败时返回空指针。 | sizeof(T)不可以大于编译结果中指定的最大tiling data长度。 |
| GetRawTilingData | 获取无类型的tiling data指针。 | 无 | tiling data指针，失败时返回空指针。 | 无 |
| GetWorkspaceSizes | 获取workspace sizes指针，workspace大小以字节为单位。 | const size_t workspace_count | workspace sizes指针。 | 无 |
| GetWorkspaceNum | 获取workspace个数。 | 无 | workspace的个数。 | 无 |
| GetPlatformInfo | 获取PlatFormInfos指针。PlatformInfos类用于管理和查询硬件平台的相关信息，包括 核数、内存带宽等。 | 无 | PlatformInfos指针承载的是内部的硬件平台信息，这个信息作为PlatformAscendC的 输入，开发者通过PlatformAscendC提供的方法获取硬件平台信息。 | 无 |
| GetCompileInfo | 获取编译信息CompileInfo。 本方法用以获取算子TilingParse解析出来的编译信息，具体信息看具体算子对应的 CompileInfo结构体。例如，对于Add算子来说，其编译信息如下： struct AddCompileInfo { int64_t a; // 输入a int64_t b; // 输入b }; | 无 | template<typename T> const T *GetCompileInfo() const；返回一个指定类型T的 CompileInfo的指针。 const void *GetCompileInfo() const；返回一个任意类型的CompileInfo的指针。 | 无 |
| SetScheduleMode | 设置算子在NPU上执行时的调度模式。 | const uint32_t schedule_mode | 设置成功时返回“ge::GRAPH_SUCCESS”。 设置失败时返回 “ge::GRAPH_FAILED”。 关于graphStatus的定义，请参见3.37 ge::graphStatus。 | 无 |
| GetScheduleMode | 获取算子在NPU上执行时的调度模式。 | 无 | 返回schedule_mode。 ● 0 ：普通模式，默认情况下为普通模式。 ● 1 ：batchmode模式，仅在模型执行场景且模型中存在核间同步算子时需要设置该 模式。该模式不支持直接或者间接通过单算子API执行的方式进行算子调用的场 景 。 | 无 |
| SetLocalMemorySize | 用于设置需要使用的Local Memory大小。不设置的情况下，默认为0，即算子不需要 使用Local Memory。 该接口为预留接口，为后续功能做保留，不建议开发者使用，开发者无需关注。 | const uint32_t local_memory_size | 设置成功时返回“ge::GRAPH_SUCCESS”。 关于graphStatus的定义，请参见3.37 ge::graphStatus。 | 无 |
| GetLocalMemorySize | 算子获取所需的Local Memory大小。 该接口为预留接口，为后续功能做保留，不建议开发者使用，开发者无需关注。 | 无 | 返回Local Memory大小，如果之前没有调用SetLocalMemorySize进行设置，则返回 0。 | 无 |
| GetDeterministic | 获取确定性计算配置选项。 | 无 | 0：未开启确定性配置选项。 1：开启确定性配置选项。 | 无 |
| InputIsView | 根据算子输入索引获取对应的输入是否携带非连续信息。这里的输入索引是指算子实 例化后实际的索引，不是原型定义中的索引。 | const size_t index | 返回输入Tensor是否携带非连续描述信息： ● true ：输入Tensor携带非连续描述信息 ● false ：index非法或者输入Tensor不携带非连续描述信息。 | 无 |
| GetInputStride | 根据算子输入索引获取对应的输入Stride指针。这里的输入索引是指算子实例化后实际 的索引，不是原型定义中的索引。 说 明 该接口为预留接口，为后续的功能做保留，当前版本暂不支持。 | const size_t index | 指定的输入Stride指针。关于Stride类型的定义，请参见2.29 Stride。 index非法或者Tensor不携带非连续描述信息时返回空指针。 | 无 |
| GetInputOffset | 根据算子输入索引获取对应的输入offset。这里的输入索引是指算子实例化后实际的索 引，不是原型定义中的索引。 说 明 该接口为预留接口，为后续的功能做保留，当前版本暂不支持。 | const size_t index | 指定的输入offset。当输入index非法或者Tensor不携带非连续描述信息时返回-1。 | 无 |
| OutputIsView | 根据算子输出索引获取对应的输出是否携带非连续信息。这里的输出索引是指算子实 例化后实际的索引，不是原型定义中的索引。 说 明 该接口为预留接口，为后续的功能做保留，当前版本暂不支持。 | const size_t index | 返回输出Tensor是否携带非连续描述信息： ● true ：输出Tensor携带非连续描述信息 ● false ：index非法或者输出Tensor不携带非连续描述信息。 | 无 |
| GetOutputStride | 根据算子输出索引获取对应的输出Stride指针。这里的输出索引是指算子实例化后实际 的索引，不是原型定义中的索引。 说 明 该接口为预留接口，为后续的功能做保留，当前版本暂不支持。 | const size_t index | 指定的输入Stride指针。关于Stride类型的定义，请参见2.29 Stride。 index非法或者Tensor不携带非连续描述信息时返回空指针。 | 无 |
| GetOutputOffset | 根据算子输出索引获取对应的输出offset。这里的输出索引是指算子实例化后实际的索 引，不是原型定义中的索引。 说 明 该接口为预留接口，为后续的功能做保留，当前版本暂不支持。 | const size_t index | 指定的输出offset。当输出index非法或者Tensor不携带非连续描述信息时返回-1。 | 无 |
| OptionalInputIsView | 根据算子原型定义中的输入索引获取对应的可选输入Tensor是否携带非连续描述信 息。 说 明 该接口为预留接口，为后续的功能做保留，当前版本暂不支持。 | const size_t ir_index | 返回指定ir_index的输入Tensor是否携带非连续描述信息： ● true ：指定ir_index的输入Tensor携带非连续描述信息。 ● false ：输入ir_index非法或该INPUT没有实例化或该Tensor未携带非连续描述信 息。 | 无 |
| GetOptionalInputStride | 根据算子原型定义中的输入索引获取对应的可选输入Tensor的Stride指针。 说 明 该接口为预留接口，为后续的功能做保留，当前版本暂不支持。 | const size_t ir_index | 指定ir_index的输入Tensor的Stride指针。关于Stride类型的定义，请参见2.29 Stride。 当输入ir_index非法或该INPUT没有实例化或该Tensor未携带非连续描述信息时，返回 空指针。 | 无 |
| GetOptionalInputOffset | 根据算子原型定义中的输入索引获取对应的可选输入Tensor的offset。 说 明 该接口为预留接口，为后续的功能做保留，当前版本暂不支持。 | const size_t ir_index | 指定ir_index的输入Tensor的offset。当输入ir_index非法或该INPUT没有实例化或该 Tensor未携带非连续描述信息时，返回-1。 | 无 |
| DynamicInputIsView | 根据算子原型定义中的输入索引获取对应的动态输入Tensor是否携带非连续描述信 息。 说 明 该接口为预留接口，为后续的功能做保留，当前版本暂不支持。 | const size_t ir_index, const size_t relative_index | 返回指定ir_index的输入Tensor是否携带非连续描述信息： ● true ：指定ir_index的输入Tensor携带非连续描述信息。 ● false ：输入ir_index非法或该INPUT没有实例化或该Tensor未携带非连续描述信 息。 | 无 |
| GetDynamicInputStride | 根据算子原型定义中的输入索引获取对应的动态输入Tensor的Stride指针。 说 明 该接口为预留接口，为后续的功能做保留，当前版本暂不支持。 | const size_t ir_index, const size_t relative_index | 指定的输入Tensor的stride指针。ir_index或relative_index非法或Tensor不携带非连续 描述信息时，返回空指针。 | 无 |
| GetDynamicInputOffset | 根据算子原型定义中的输入索引获取对应的动态输入Tensor的offset。 说 明 该接口为预留接口，为后续的功能做保留，当前版本暂不支持。 | const size_t ir_index, const size_t relative_index | 指定的输入Tensor的offset信息。ir_index或relative_index非法或Tensor不携带非连续 描述信息时，返回-1。 | 无 |
| RequiredInputIsView | 根据算子原型定义中的输入索引获取对应的必选输入Tensor是否携带非连续描述信 息。 说 明 该接口为预留接口，为后续的功能做保留，当前版本暂不支持。 | const size_t ir_index | 返回指定ir_index的输入Tensor是否携带非连续描述信息： ● true ：指定ir_index的输入Tensor携带非连续描述信息。 ● false ：指定ir_index非法或该INPUT没有实例化或该Tensor未携带非连续描述信 息。 | 无 |
| GetRequiredInputStride | 根据算子原型定义中的输入索引获取对应的必选输入Tensor的Stride指针。 说 明 该接口为预留接口，为后续的功能做保留，当前版本暂不支持。 | const size_t ir_index | 指定的输入Tensor的Stride指针。关于Stride类型的定义，请参见2.29 Stride。 当输入ir_index非法或Tensor不携带非连续描述信息时，返回空指针。 | 无 |
| GetRequiredInputOffset | 根据算子原型定义中的输入索引获取对应的必选输入Tensor的offset。 说 明 该接口为预留接口，为后续的功能做保留，当前版本暂不支持。 | const size_t ir_index | 指定的输入Tensor的offset。当输入ir_index非法或Tensor不携带非连续描述信息时， 返回-1。 | 无 |
| TilingData<br>operator= | TilingData类的构造函数。 | const TilingData &<br>TilingData && | 无 | 无 |
| GetCapacity | 获取本实例可容纳的最大tiling data长度。 | 无 | 最大tiling data长度。 | 无 |
| GetDataSize | 获取tiling data长度。 | 无 | tiling data长度。 | 无 |
| SetDataSize | 设置tiling data长度。 | const size_t size | 无 | 无 |
| GetData | 获取TilingData的数据指针。 | 无 | data指针。 | 无 |
| Append | 向后添加tiling data，若添加超过可容纳的最大长度，则添加失败。 | const T &data<br>const T *data, size_t append_num | ● 成功返回ge::GRAPH_SUCCESS。 ● 失败返回ge::GRAPH_FAILED。 | 添加的tiling data必须为符合standard_layout，即内存平铺。 |
| CreateCap | 根据指定的最大容量创建一个TilingData类实例。 | const size_t cap_size | TilingData的实例指针。 | 无 |
| CalcTotalSize | 通过最大容量计算TilingData实例所占用的内存空间。 | const size_t cap_size, size_t &total_size | ● 成功返回：ge::GRAPH_SUCCESS。 ● 失败返回：ge::GRAPH_FAILED。 | 无 |
| Init | 初始化TilingData。 | const size_t cap_size, void *const data | 无 | 无 |
| AppendConvertedAttrVal | 将RuntimeAttrs内存中的第index个属性，从src_type数据类型转成dst_type数据类型 后，追加在当前的tilingdata后面。 | const RuntimeAttrs *attrs, const size_t attr_index, const AttrDataType src_type, const AttrDataType dst_type | ● 成功返回：ge::GRAPH_SUCCESS。 ● 失败返回：ge::GRAPH_FAILED。 | 无 |
| operator<< | 使用<<运算符重载的方式，实现向后添加tiling data的功能。若添加超过可容纳的最 大长度，则忽略本次操作。 使用<<添加tiling data，可以实现和2.36.7 Append相同的功能，使用该运算符更加直 观方便。 | TilingData &out, const T &data | 追加完data的TilingData对象。 | 无 |
| Expand | 该函数用于将TilingData扩展指定的大小。 | size_t size | 返回扩展对应size后TilingData的内存地址。 | 扩展后的总大小不能超过TilingData的最大容量。 |
| MutableData | 获取首个元素的指针地址，[MutableData(), reinterpret_cast<T *>(MutableData()) + GetSize()) 中的数据即为当前容器中保存的数据。 与GetData接口相比，指针地址指向的内容可以修改。 | 无 | 首个元素的指针地址。 | 无 |
| GetData | 获取首个元素的指针地址，[GetData(), reinterpret_cast<T *>(GetData()) + GetSize()) 中的数据即为当前容器中保存的数据。 | 无 | 首个元素的指针地址。 | 无 |
| Allocator<br>~Allocator<br>operator= | Allocator构造函数和析构函数。 | const Allocator & | 无 | 纯虚类需要用户派生。 |
| Malloc | 在用户内存池中根据指定size大小申请device内存。 | size_t size | 无 | 纯虚函数用户必须实现。 |
| Free | 根据指定的MemBlock释放内存到内存池。 | MemBlock *block | 无 | 纯虚函数用户必须实现。 |
| MallocAdvise | 在用户内存池中根据指定size大小申请device内存，建议申请的内存地址为addr。 | size_t size, void *addr | 无 | 虚函数需要用户实现，如若未实现，默认同3.1.2 Malloc功能相同。 3.2 AscendString |
| AscendString<br>~AscendString | AscendString构造函数和析构函数。 | const char_t *const name<br>const char_t *const name, size_t length | 无 | 无 |
| GetString | 获取字符串地址。 | 无 | 无 | 无 |
| Find | 查找子串在当前字符串中的位置。 | const AscendString &ascend_string | 无 | 无 |
| Hash | 返回字符串的哈希值。 | 无 | 无 | 无 |
| GetLength | 获取字符串的长度。 | 无 | 无 | 无 |
| FrameworkRegistry 类构造函数和析构函数 | FrameworkRegistry构造函数和析构函数。 | const FrameworkRegistry & | 无 | 无 |
| GetAutoMappingSubgraphIOIndexFunc | 根据网络类型，获取已经注册的自动映射函数。 | domi::FrameworkType framework | 无 | 无 |
| AddAutoMappingSubgraphIOIndexFunc | 注册的具体网络类型的自动映射函数。 | domi::FrameworkType framework, AutoMappingSubgraphIOIndexFunc fun | 无 | 无。 3.5 IntegerChecker |
| Compat | 检查入参的数值是否超过指定数据类型T所能表示的数值范围。 | const T1 v | 返回bool类型： ● 如果数值v在数据类型T的表示范围内，返回true。 ● 如果数值v超出数据类型T的表示范围，返回false。 | 无 |
| ~KernelLaunchInfo<br>KernelLaunchInfo<br>operator= | KernelLaunchInfo构造函数和析构函数。 | const KernelLaunchInfo &other<br>KernelLaunchInfo &&other | 无 | 无 |
| LoadFromData | 提供将序列化后的Task任务反序列化的能力，主要用于在GenerateTask函数中，将框 架构造的Task反序列化后，修改其参数使用。 | const gert::ExeResGenerationContext *context, const std::vector<uint8_t> &data | 返回data入参反序列化后的结果。 | 无 |
| CreateAicpuKfcTask | 创建一个AI CPU的KFC Task。 | const gert::ExeResGenerationContext *context, const char *so_name, const char *kernel_name | 返回创建出的AI CPU KFC Task信息。 | 无 |
| CreateHcomRecordTask | 创建一个Record task，此Task用于唤醒其他流上的与其有相同group_name的Wait Task。 | const gert::ExeResGenerationContext *context, const char *group_name = "group" | 返回创建出来的Record Task信息。 | group_name必须与算子原型中定义的属性一致。例如，某个mc2算子定义了一个属性 group_ep，则可以使用group_name为group_ep创建Record任务和Wait任务。 |
| CreateHcomWaitTask | 创建一个Wait Task，此Task用于阻塞流，当与其有相同group_name的Record Task被 执行时，阻塞会被解除。 | const gert::ExeResGenerationContext *context, const char *group_name = "group" | 返回创建出来的Wait Task信息。 | group_name必须与算子原型中定义的属性一致。例如，某个mc2算子定义了一个属性 group_ep，则可以使用group_name为group_ep创建Record任务和Wait任务。 |
| Serialize | 将KernelLaunchInfo序列化成数据流。 | 无 | 返回序列化后的数据流。 | 无 |
| GetStreamId | 获取当前Task所在流的id。 | 无 | 返回当前Task所在流的id，默认值为0。 异常时，返回int32_max。 | 无 |
| SetStreamId | 设置Task的流id。 | uint32_t stream_id | 无 | 无 |
| GetBlockDim | 获取算子BlockDim。 | 无 | 返回此算子Task的BlockDim值，默认值为0。 异常时返回int32_max。 | 无 |
| SetBlockDim | 设置算子BlockDim。 | uint32_t block_dim | 设置成功时返回“ge::GRAPH_SUCCESS”。 关于graphStatus的定义，请参见3.37 ge::graphStatus。 | 无 |
| GetArgsFormat | 获取算子的ArgsFormat。 | 无 | 成功时返回算子的ArgsFormat。 失败时，返回nullptr。 | 只有AI CPU和AI Core类型的任务能获取到ArgsFormat。 |
| SetArgsFormat | 设置算子的ArgsFormat。 | const char *args_format | 设置成功时返回“ge::GRAPH_SUCCESS”。 关于graphStatus的定义，请参见3.37 ge::graphStatus。 | 只有AI CPU和AI Core类型的任务需要设置ArgsFormat。 |
| GetSoName | 获取AI CPU任务的so名称。 | 无 | 获取成功时返回算子的so名称。 获取失败时，返回nullptr。 | 只有AI Cpu任务可以获取到so名称。 |
| GetKernelName | 获取AI CPU任务的Kernel入口函数名字。 | 无 | 获取成功时返回算子的Kernel入口函数名字。 获取失败时，返回nullptr。 | 只有AI Cpu任务可以获取到Kernel入口函数名字。 |
| MemBlock<br>allocator_<br>~MemBlock | MemBlock构造函数和析构函数。 | Allocator &allocator, void *addr, size_t block_size<br>allocator<br>addr<br>1U<br>block_size | 无 | 用户继承3.1 Allocator后，申请内存需要返回MemBlock类型指针，用户只需按构造 函数构造MemBlock对象即可，析构函数根据用户需求可以自定义，避免内存泄露。 |
| GetAddr | ● 获取只读的device内存地址。 ● 获取可读写的device内存地址。 | 无 | 无 | 无 |
| GetSize | 获取device内存对应的大小。 | 无 | 无 | 无 |
| SetSize | 设置device内存地址大小。 | const size_t mem_size | 无 | 无 |
| Free | MemBlock的引用计数减为0时，释放MemBlock到内存池。 | 无 | 无 | 无 |
| AddCount | MemBlock引用计数加1。 | 无 | 无 | 无 |
| SubCount | MemBlock引用计数减1。 | 无 | 无 | 无 |
| GetCount | 获取MemBlock的引用计数。 | 无 | 无 | 无。 3.9 OpLibRegister |
| OpLibRegister<br>operator=<br>~OpLibRegister | OpLibRegister的构造函数和析构函数。 | const char_t *vendor_name<br>OpLibRegister &&other<br>const OpLibRegister &other<br>const OpLibRegister &<br>OpLibRegister && | 返回一个OpLibRegister对象。 | 无 |
| RegOpLibInit | 注册自定义算子动态库的初始化函数。 | OpLibInitFunc func | 返回一个OpLibRegister对象，该对象新增注册了OpLibInitFunc函数func。 | 无 |
| OpReceiver<br>~OpReceiver | OpReceiver构造函数，接收自定义算子的注册信息。 | OpRegistrationData &reg_data | 无 | 无。 3.11 OpRegistrationData |
| OpRegistrationData<br>~OpRegistrationData | OpRegistrationData构造函数和析构函数。 | const std::string &om_optype<br>const char_t *om_optype | 无 | 无 |
| REGISTER_CUSTOM_OP 宏 | 按指定名称注册算子。 宏原型 REGISTER_CUSTOM_OP(name) | name 输入 算子类型名称。 | 无 | 无 |
| FrameworkType | 设置原始模型的框架类型。 | const domi::FrameworkType &fmk_type | 无 | 无 |
| OriginOpType | 设置原始模型的算子类型或算子类型列表。 | const std::vector<ge::AscendString> &ori_op_type_list<br>const char_t *ori_op_type<br>const std::initializer_list<std::string> &ori_optype_list<br>const std::string &ori_optype | 无 | 无 |
| ParseParamsFn | 注册解析算子属性的函数。 | const ParseParamFunc &parseParamFn | 无 | 对于自定义算子插件，ParseParamsFn后续版本将会废弃，请使用3.11.7 ParseParamsByOperatorFn接口进行算子属性的解析。 若用户已使用ParseParamsFn接口进行了算子插件的开发，请执行如下操作进行新接 口适配： 1. 请重新使用3.11.7 ParseParamsByOperatorFn接口进行算子插件的开发。 2. 请基于新版本自定义算子样例工程的编译脚本重新进行自定义算子工程的编译。 回调函数 ParseParamFunc 用户自定义并实现FusionParseParamFunc类函数，完成原始模型中算子属性到适配昇 腾AI处理器的模型中算子属性映射，将结果填到Operator类中。 using ParseParamFunc = std::function<domi::Status(const google::protobuf::Message *, ge::Operator &)> ● 第一个参数为输入，protobuf格式的数据结构（来源于原始模型的prototxt文 件），包含算子属性信息。 ● 第二个参数为输出，适配昇腾AI处理器的模型的算子数据结构，保存算子信息。 |
| ParseParamsByOperatorFn | 注册解析用户自定义算子属性的函数 | const ParseParamByOpFunc &parse_param_by_op_fn | 无 | 无 |
| FusionParseParamsFn | 注册解析融合算子属性的函数。 | const FusionParseParamFunc &fusionParseParamFn | 无 | 对于融合算子插件，FusionParseParamsFn接口后续版本将会废弃，请使用3.11.9 FusionParseParamsFn（Overload）接口进行融合算子属性的解析。 回调函数 FusionParseParamFunc 用户自定义并实现FusionParseParamFunc类函数，完成原始模型中属性到适配昇腾AI 处理器的模型中属性的映射，将结果填到Operator类中。 Status FusionParseParamFunc(const vector<const google::protobuf::Message *> &v_op_origin, ge::Operator &op_dest) 表 3-4 参数说明 参数 输入/输出 说明 v_op_origin 输入 一组scope内的protobuf格式的数据结构（来 源于原始模型的prototxt文件），包含算子属 性信息。 op_dest 输出 融合算子数据结构，保存融合算子信息。 |
| FusionParseParamsFn（Overload） | 注册解析融合算子属性的函数，为3.11.8 FusionParseParamsFn的重载函数。 | const FusionParseParamByOpFunc &fusion_parse_param_fn | 无 | 无 |
| ParseSubgraphPostFn | 根据算子类型，注册算子的子图中输入输出节点跟算子的输入输出的对应关系函数实 现。 | const ParseSubgraphFunc &subgraph_post_fn<br>const ParseSubgraphFuncV2 &subgraph_post_fn | 无 | 无。 回调函数 ParseSubgraphFuncV2 用户自定义并实现ParseSubgraphFuncV2函数，完成解析子图中输入输出节点跟算子 的输入输出的对应关系功能，回调函数原型定义如下： Status ParseSubgraphFuncV2(const ge::AscendString &subgraph_name, const ge::Graph &graph) 表 3-6 参数说明 参数 输入/输出 说明 subgraph_name 输入 子图名字。 graph 输出 构造的子图。 |
| ParseOpToGraphFn | 注册实现算子一对多子图映射的函数，即将算子映射为多个算子。 | const ParseOpToGraphFunc &parse_op_to_graph_fn | 无 | 实现一对多子图映射时，插件注册时首先需要将原始框架中的算子映射成昇腾AI处理 器中的PartitionedCall算子，并在ParseParamsByOperatorFn函数中使用“SetAttr” 接口设置original_type。 实现样例请参见调用示例。 回调函数 ParseOpToGraphFunc 用户自定义并实现ParseOpToGraphFunc函数，通过IR模型构建方式完成一对多子图的 构造，构图详细介绍请参考《图模式开发指南》。 回调函数原型定义如下： Status ParseOpToGraphFunc(const ge::Operator &op, ge::Graph &graph) 表 3-7 参数说明 参数 输入/输出 说明 op 输入 PartitionedCall算子数据结构，Operator类对 象。 graph 输出 构造的子图。 子图输入输出关系构建方式如下： ● 输入：通过添加Data节点标识，Data节点的index属性表示原节点的第index个输 入边。 ● 输出：通过Graph::SetOutputs()接口设置，该接口的入参为 std::vector<std::pair<Operator, std::vector<size_t>>>，输出边按照设置的输出 顺序相连。 |
| ImplyType | 设置算子执行方式。 | const domi::ImplyType &imply_type | 无 | 无 |
| DelInputWithCond | 根据算子属性，删除算子指定输入边。 | int32_t inputIdx, const std::string &attrName, bool attrValue<br>int32_t input_idx, const char_t *attr_name, bool attr_value | 无 | 无 |
| DelInputWithOriginalType | 根据算子类型，删除算子指定输入边。 | int32_t input_idx, const std::string &ori_type<br>int32_t input_idx, const char_t *ori_type | 无 | 无 |
| GetImplyType | 获取算子执行方式。 | 无 | 无 | 无 |
| GetOmOptype | 获取模型的算子类型。 | ge::AscendString &om_op_type | 无 | 无 |
| GetOriginOpTypeSet | 获取原始模型的算子类型集合。 | std::set<ge::AscendString> &ori_op_type | 无 | 无 |
| GetFrameworkType | 获取原始模型的框架类型。 | 无 | 无 | 无 |
| GetParseParamFn | 获取解析算子属性的函数。 | 无 | 无 | GetParseParamFn接口后续版本将会废弃，请使用3.11.7 ParseParamsByOperatorFn接口获取算子属性。 |
| GetParseParamByOperatorFn | 获取解析算子属性的函数。 | 无 | 无 | 无 |
| GetFusionParseParamFn | 获取解析融合算子属性的函数。 | 无 | 无 | GetFusionParseParamFn接口后续版本将会废弃，请使用3.11.22 GetFusionParseParamByOpFn接口获取融合算子的属性。 |
| GetFusionParseParamByOpFn | 获取解析融合算子属性的函数。 | 无 | 无 | 无 |
| GetParseSubgraphPostFn | 根据算子类型，获取算子注册的子图中输入输出节点跟算子的输入输出的对应关系实 现的函数对象。 | ParseSubgraphFuncV2 &func<br>const std::string &subgraph_name, const ge::Graph &graph<br>const ge::AscendString &subgraph_name, const ge::Graph &graph | 无 | 无 |
| GetParseOpToGraphFn | 获取将算子映射为一对多子图的实现函数。 | 无 | 无 | 无 |
| AutoMappingFn | 自动映射回调函数。 | const google::protobuf::Message *op_src, ge::Operator &op | 无 | 若原始TensorFlow算子与适配昇腾AI处理器的算子属性无法一一映射， AutoMappingFn函数无法应用于回调函数ParseParamsByOperatorFn中，此种场景 下，请在回调函数ParseParamsByOperatorFn中使用3.11.26 AutoMappingByOpFn接口进行可以映射成功的属性的自动解析，使用示例请参见调 用示例。 |
| AutoMappingByOpFn | 自动映射回调函数。 | const ge::Operator &op_src, ge::Operator &op | 无 | 无 |
| AutoMappingFnDynamic | 动态输入/输出算子的自动映射回调函数。 | const google::protobuf::Message *op_src, ge::Operator &op, std::map<std::string, std::pair<std::string, std::string>> dynamic_name_attr_value, int32_t in_pos = -1, int32_t out_pos = -1 | 无 | 若原始TensorFlow算子与适配昇腾AI处理器的算子属性无法一一映射， AutoMappingFnDynamic函数无法应用于回调函数ParseParamsByOperatorFn中， 此种场景下，请在回调函数ParseParamsByOperatorFn中使用3.11.28 AutoMappingByOpFnDynamic接口进行可以映射成功的属性的自动解析，使用示例 请参见调用示例。 代码示例 动态输入的代码示例： // register MapStage op to GE Status MapStageMapping(const google::protobuf::Message* op_src, ge::Operator& op) { map<string, pair<string, string>> value; value["in"] = pair<string, string>("values", "fake_dtypes"); AutoMappingFnDynamic(op_src, op, value); return SUCCESS; } REGISTER_CUSTOM_OP("MapStage") .FrameworkType(TENSORFLOW) .OriginOpType("MapStage") .ParseParamsFn(MapStageMapping) .ImplyType(ImplyType::AI_CPU); 动态输出的代码示例： Status AutoMappingFnSplit(const google::protobuf::Message* op_src, ge::Operator& op) { map<string, pair<string, string>> value; value["out"] = pair<string, string>("y", "num_split"); AutoMappingFnDynamic(op_src, op, value); return SUCCESS; } REGISTER_CUSTOM_OP("Split") .FrameworkType(TENSORFLOW) .OriginOpType("Split") .ParseParamsFn(AutoMappingFnSplit) .ImplyType(ImplyType::TVM); |
| AutoMappingByOpFnDynamic | 动态输入/输出算子的自动映射回调函数。 | const ge::Operator &op_src, ge::Operator &op, const std::vector<DynamicInputOutputInfo> &dynamic_name_attr_value | 无 | 无 |
| AutoMappingSubgraphIndex | 设置子图的输入输出和主图对应父节点输入输出的对应关系。 | int32_t data_index<br>int32_t netoutput_index<br>int32_t data_index, int32_t &parent_input_index<br>int32_t netoutput_index, int32_t &parent_output_index | 无 | 无 |
| InputReorderVector | 支持在算子插件中调整算子的输入参数顺序，此接口为内部使用接口，外部开发者无 需关注。 | const std::vector<int32_t> &input_order | 无 | 无。 3.12 PassReceiver |
| PassReceiver<br>~PassReceiver | 无 | PassRegistrationData &reg_data | PassReceiver构造函数返回PassReceiver类型的对象。 | 无 3.13 PassRegistrationData |
| PassRegistrationData<br>~PassRegistrationData | 无 | std::string pass_name | PassRegistrationData构造函数返回PassRegistrationData类型的对象。 | 无 |
| CustomAllocateStreamPassFn | 无 | const CustomAllocateStreamPassFunc &allocate_stream_pass_fn | 返回自身对象的引用。 | 无。 回调函数 CustomAllocateStreamPassFunc 用户自定义并实现CustomAllocateStreamPassFunc类函数，即自定义的逻辑流分配函 数。 Status CustomAllocateStreamPassFunc(const ConstGraphPtr &graph, StreamPassContext &stream_context) 表 3-8 参数说明 参数名 输入/输 出 说明 graph 输入 待分配逻辑流的图 stream_cont ext 输入 逻辑流分配上下文，可通过该上下文申请新stream id， 设置节点的stream id等。 - 输出 ● SUCCESS ：成功。 ● 其他值：失败。 |
| CustomPassFn | 无 | const CustomPassFunc &custom_pass_fn | 返回自身对象的引用。 | 无 回调函数 CustomPassFunc 用户自定义并实现CustomPassFunc类函数，即自定义的改图函数。 Status CustomPassFunc(GraphPtr &graph, CustomPassContext &custom_context) 表 3-9 参数说明 参数名 输入/输 出 说明 graph 输入 要修改的图。 custom_cont ext 输入 维测类对象，通过此对象向框架注册维测信息。 - 输出 ● SUCCESS ：成功。 ● 其他值：失败。 |
| GetCustomAllocateStreamPass | 无 | 无 | 获取到的执行函数。 | 无 |
| GetCustomPassFn | 无 | 无 | 获取到的执行函数。 | 无 |
| GetStage | 无 | 无 | Stage执行阶段。 | 无 |
| Stage | Promote类用于表示输出数据类型为输入或属性指定的数据类型间的提升类型。 | const CustomPassStage stage | 返回PassRegistrationData对象。 | 无 3.14 Promote |
| Shape<br>~Shape | Shape构造函数和析构函数。 | const std::vector<int64_t> &dims | 无 | 无 |
| GetDim | 获取Shape第idx维的长度。 | size_t idx | 无 | 无 |
| GetDims | 获取Shape所有维度组成的向量。 | 无 | 无 | 无 |
| GetDimNum | 获取Shape的维度个数。 | 无 | 无 | 无 |
| GetShapeSize | 获取Shape中所有dim的累乘结果。 | 无 | 无 | 无 |
| SetDim | 将Shape中第idx维度的值设置为value。 | size_t idx, int64_t value | 无 | 使用SetDim接口前，只能使用Shape(const std::vector<int64_t>& dims)构造shape对 象。如果使用Shape()构造shape对象，使用SetDim接口将返回失败。 3.16 TensorDescInfo struct TensorDescInfo { Format format_ = FORMAT_RESERVED; /* tbe op register support format */ DataType dataType_ = DT_UNDEFINED; /* tbe op register support datatype */ }; Format为枚举类型，定义请参考3.39 Format。 DataType为枚举类型，定义请参考3.38 DataType。 3.17 TensorDesc TensorDesc的拷贝构造和赋值操作均为值拷贝，不共享TensorDesc信息。 TensorDesc的Move构造和Move赋值，会将原有TensorDesc信息移动到新的 TensorDesc对象中。 |
| TensorDesc<br>~TensorDesc<br>operator= | TensorDesc构造函数和析构函数。 | Shape shape, Format format = FORMAT_ND, DataType dt = DT_FLOAT<br>const TensorDesc &desc<br>TensorDesc &&desc | 无 | 无 |
| GetConstData | 如果TensorDesc是常量节点的描述，获取TensorDesc中的权重值。 | uint8_t **const_data_buffer, size_t &const_data_len | 无 | 无 |
| GetDataType | 获取TensorDesc所描述Tensor的数据类型。 | 无 | 无 | 由于返回的DataType信息为值拷贝，因此修改返回的DataType信息，不影响 TensorDesc中已有的DataType信息。 |
| GetExpandDimsRule | 获取Tensor的补维规则。 | AscendString &expand_dims_rule | 无 | 无 |
| GetFormat | 获取TensorDesc所描述的Tensor的Format。 | 无 | 无 | 由于返回的Format信息为值拷贝，因此修改返回的Format信息，不影响TensorDesc中 已有的Format信息。 |
| GetName | 获取TensorDesc所描述Tensor的名称。 | AscendString &name | 无 | 无 |
| GetOriginFormat | 获取TensorDesc所描述Tensor的原始Format。 该Format是指原始网络模型的Format。 | 无 | 无 | 无 |
| GetOriginShape | 获取TensorDesc所描述Tensor的原始Shape。 | 无 | 无 | 无 |
| GetPlacement | 获取Tensor中数据地址的类型。 | 无 | 无 | 无 |
| GetRealDimCnt | 获取TensorDesc所描述Tensor的实际维度个数。 | 无 | 无 | 无 |
| GetShape | 获取TensorDesc所描述Tensor的Shape。 | 无 | 无 | 由于返回的Shape信息为值拷贝，因此修改返回的Shape信息，不影响TensorDesc中已 有的Shape信息。 |
| GetShapeRange | 获取设置的shape变化范围。 | std::vector<std::pair<int64_t,int64_t>> &range | 无 | 无 |
| GetSize | 获取TensorDesc所描述Tensor的数据大小。 | 无 | 无 | 无 |
| SetConstData | 如果TensorDesc是常量节点的描述，向TensorDesc中设置权重值。 | std::unique_ptr<uint8_t[]> const_data_buffer, const size_t &const_data_len | 无 | 无 |
| SetDataType | 向TensorDesc中设置Tensor的数据类型。 | DataType dt | 无 | 无 |
| SetExpandDimsRule | 设置补维规则。补维是指在原有shape的基础上，添加一到多个维度。例如原 shape[2,2]有两根轴，那么在两根轴中间补两维后的shape为[2,1,1,2]，补维后shape 的第0、3根轴被称为原始轴，第1、2根轴被称为补维轴。 通过1和0描述补维规则，1代表当前轴为补维轴，0代表当前轴为原始轴，从左到右依 次代表当前shape每根轴的来源，例如： 表 3-10 补维规则示例 补维规则 补维前shape 补维后shape 0110 [2, 2] [2, 1, 1, 2] 100 [2, 3] [1, 2, 3] 1000 [2, 3] 补维规则与补维前shape 不匹配，规则指定原始轴 有3根，但原始shape只有 2根轴，补维报错。 GE框架对外提供指定运行时格式（整网的输入输出节点的运行时格式）的能力，用于 减少不必要的格式转换开销，获取更大的性能收益。开发者自行指定运行时格式的场 景下，有两种方式来设置配套的运行时shape： ● 开发者自行指定运行时shape。 ● 框架推导运行时shape，此时，如果原始shape维度小于原始格式表达的维度，需 要通过该接口同步设置补维规则，框架侧基于该补维规则设置运行时的shape。 | const AscendString &expand_dims_rule | 无 | 无 |
| SetFormat | 向TensorDesc中设置Tensor的Format。 | Format format | 无 | 无 |
| SetName | 向TensorDesc中设置Tensor的名称。 | const std::string &name<br>const char_t *name | 无 | 无 |
| SetOriginFormat | 向TensorDesc中设置Tensor的原始Format。 该Format是指原始网络模型的Format。 | Format origin_format | 无 | 无 |
| SetOriginShape | 向TensorDesc中设置Tensor的原始Shape。 该Shape是指原始网络模型的Shape。 | const Shape &originShape | 无 | 无 |
| SetPlacement | 设置Tensor的数据存放的位置。 | Placement placement | 无 | 无 |
| SetRealDimCnt | 向TensorDesc中设置Tensor的实际维度数目。 通过GetShape接口返回的Shape的维度可能存在补1的场景，因此可以通过该接口设 置Shape的实际维度个数。 | const int64_t real_dim_cnt | 无 | 无 |
| SetSize | 向TensorDesc中设置Tensor的数据大小。 | int64_t size | 无 | 无 |
| SetShape | 向TensorDesc中设置Tensor的Shape。 | const Shape &shape | 无 | 无 |
| SetShapeRange | 设置shape的变化范围。 | const std::vector<std::pair<int64_t,int64_t>> &range | 无 | 无 |
| SetUnknownDimNumShape | 设置tensor的shape为{-2}，用来表示tensor是完全未知的。 | 无 | 无 | 无 |
| SetReuseInputIndex | 设置算子输出TensorDesc复用内存的输入TensorDesc的序号。 | const uint32_t idx | 无 | 无 |
| Update | 更新TensorDesc的Shape、Format、DataType属性。 | const Shape &shape, Format format = FORMAT_ND, DataType dt = DT_FLOAT | 无 | 无。 3.18 TensorType TensorType类用以定义输入或者输出支持的数据类型，TensorType提供以下接口指定 支持的数据类型： struct TensorType { explicit TensorType(DataType dt); TensorType(const std::initializer_list<DataType> &initial_types); static TensorType ALL() { return TensorType{DT_BOOL, DT_COMPLEX128, DT_COMPLEX64, DT_DOUBLE, DT_FLOAT, DT_FLOAT16, DT_INT16, DT_INT32, DT_INT64, DT_INT8, DT_QINT16, DT_QINT32, DT_QINT8, DT_QUINT16, DT_QUINT8, DT_RESOURCE, DT_STRING, DT_UINT16, DT_UINT32, DT_UINT64, DT_UINT8, DT_BF16, DT_COMPLEX32}; } static TensorType QuantifiedType() { return TensorType{DT_QINT16, DT_QINT32, DT_QINT8, DT_QUINT16, DT_QUINT8}; } static TensorType OrdinaryType() { return TensorType{DT_BOOL, DT_COMPLEX128, DT_COMPLEX64, DT_DOUBLE, DT_FLOAT, DT_FLOAT16, DT_INT16, DT_INT32, DT_INT64, DT_INT8, DT_UINT16, DT_UINT32, DT_UINT64, DT_UINT8, DT_BF16, DT_COMPLEX32}; } static TensorType BasicType() { return TensorType{DT_COMPLEX128, DT_COMPLEX64, DT_DOUBLE, DT_FLOAT, DT_FLOAT16, DT_INT16, DT_INT32, DT_INT64, DT_INT8, DT_QINT16, DT_QINT32, DT_QINT8, DT_QUINT16, DT_QUINT8, DT_UINT16, DT_UINT32, DT_UINT64, DT_UINT8, DT_BF16, DT_COMPLEX32}; } static TensorType NumberType() { return TensorType{DT_COMPLEX128, DT_COMPLEX64, DT_DOUBLE, DT_FLOAT, DT_FLOAT16, DT_INT16, DT_INT32, DT_INT64, DT_INT8, DT_QINT32, DT_QINT8, DT_QUINT8, DT_UINT16, DT_UINT32, DT_UINT64, DT_UINT8, DT_BF16, DT_COMPLEX32}; } static TensorType RealNumberType() { return TensorType{DT_DOUBLE, DT_FLOAT, DT_FLOAT16, DT_INT16, DT_INT32, DT_INT64, DT_INT8, DT_UINT16, DT_UINT32, DT_UINT64, DT_UINT8, DT_BF16}; } static TensorType ComplexDataType() { return TensorType{DT_COMPLEX128, DT_COMPLEX64, DT_COMPLEX32}; } static TensorType IntegerDataType() { return TensorType{DT_INT16, DT_INT32, DT_INT64, DT_INT8, DT_UINT16, DT_UINT32, DT_UINT64, DT_UINT8}; } static TensorType SignedDataType() { return TensorType{DT_INT16, DT_INT32, DT_INT64, DT_INT8}; } static TensorType UnsignedDataType() { return TensorType{DT_UINT16, DT_UINT32, DT_UINT64, DT_UINT8}; } static TensorType FloatingDataType() { return TensorType{DT_DOUBLE, DT_FLOAT, DT_FLOAT16}; } static TensorType IndexNumberType() { return TensorType{DT_INT32, DT_INT64}; } static TensorType UnaryDataType() { return TensorType{DT_COMPLEX128, DT_COMPLEX64, DT_DOUBLE, DT_FLOAT, DT_FLOAT16, DT_BF16, DT_COMPLEX32}; } static TensorType FLOAT() { return TensorType{DT_FLOAT, DT_FLOAT16, DT_BF16}; } std::shared_ptr<TensorTypeImpl> tensor_type_impl_; }; 3.19 Tensor Tensor的拷贝构造和赋值操作均共享Tensor信息，Tensor复制需使用Clone方法。 |
| Tensor<br>~Tensor | Tensor构造函数和析构函数。 | const TensorDesc &tensor_desc<br>const TensorDesc &tensor_desc, const std::vector<uint8_t> &data<br>const TensorDesc &tensor_desc, const uint8_t *data, size_t size<br>TensorDesc &&tensor_desc, std::vector<uint8_t> &&data | 无 | 无 |
| Clone | 拷贝Tensor。 | 无 | 无 | 无 |
| IsValid | 判断Tensor对象是否有效。 若实际Tensor数据的大小与TensorDesc所描述的Tensor数据大小一致，则有效。 | 无 | 无 | 无 |
| GetData | 获取Tensor中的数据。 const uint8_t* GetData() const返回的数据不可修改，uint8_t* GetData()返回的数据 可修改。 | 无 | 无 | 无 |
| GetDataType | 获取Tensor的DataType。 | 无 | 无 | 无 |
| GetExpandDimsRule | 获取Tensor的补维规则。 | AscendString &expand_dims_rule | 无 | 无 |
| GetFormat | 获取Tensor的Format。 | 无 | 无 | 无 |
| GetOriginFormat | 获取Tensor的原始Format。 该Format是指原始网络模型的Format。 | 无 | 无 | 无 |
| GetOriginShapeDim | 获取原始Shape第idx维度。 | const size_t idx | 无 | 无 |
| GetOriginShapeDimNum | 获取原始Shape的维度大小，即rank大小。 | 无 | 无 | 无 |
| GetPlacement | 获取Tensor的Placement。 | 无 | 无 | 无 |
| GetSize | 获取Tensor中的数据的大小。 | 无 | 无 | 无 |
| GetShapeDimNum | 获取Shape的维度大小，即rank大小。 | 无 | 无 | 无 |
| GetShapeDim | 获取Shape第idx维度。 | const size_t idx | 无 | 无 |
| GetTensorDesc | 获取Tensor的描述符。 | 无 | 无 | 修改返回的TensorDesc信息，不影响Tensor对象中已有的TensorDesc信息。 |
| SetData | 向Tensor中设置数据。 | std::vector<uint8_t> &&data<br>const std::vector<uint8_t> &data<br>const uint8_t *data, size_t size<br>const std::string &data<br>const char_t *data<br>const std::vector<std::string> &data<br>const std::vector<AscendString> &datas<br>uint8_t *data, size_t size, const Tensor::DeleteFunc &deleter_func | 无 | 无 |
| SetDataType | 设置Tensor的Datatype。 | const ge::DataType &dtype | 无 | 无 |
| SetExpandDimsRule | 设置Tensor的补维规则。 补维是指在原有shape的基础上，添加一到多个维度。例如原shape[2,2]有两根轴，那 么在两根轴中间补两维后的shape为[2,1,1,2]，补维后shape的第0、3根轴被称为原始 轴，第1、2根轴被称为补维轴。 通过1和0描述补维规则，1代表当前轴为补维轴，0代表当前轴为原始轴，从左到右依 次代表当前shape每根轴的来源，例如： 表 3-11 补维规则示例 补维规则 补维前shape 补维后shape 0110 [2, 2] [2, 1, 1, 2] 100 [2, 3] [1, 2, 3] 1000 [2, 3] 补维规则与补维前shape 不匹配，规则指定原始轴 有3根，但原始shape只有 2根轴，补维报错。 | const AscendString &expand_dims_rule | 无 | 无 |
| SetFormat | 设置Tensor的Format。 | const ge::Format &format | 无 | 无 |
| SetOriginFormat | 设置Tensor的原始Format。 该Format是指原始网络模型的Format。 | const ge::Format &format | 无 | 无 |
| SetOriginShapeDim | 设置原始shape第idx维度。 | const size_t idx, const int64_t dim_value | 无 | 无 |
| SetOriginShapeDimNum | 设置原始shape的维度大小，即rank大小。 | const size_t dim_num | 无 | 无 |
| SetPlacement | 设置Tensor的数据存放的位置。 | const ge::Placement &placement | 无 | 无 |
| SetShapeDimNum | 设置shape的维度大小，即rank大小。 | const size_t dim_num | 无 | 无 |
| SetShapeDim | 设置shape第idx维度。 | const size_t idx, const int64_t dim_value | 无 | 无 |
| SetTensorDesc | 设置Tensor的描述符（TensorDesc）。 | const TensorDesc &tensor_desc | 无 | 无 |
| ResetData | 释放Tensor中数据内存。 | 无 | 无 | 无。 3.20 TypeUtils |
| DataTypeToAscendString | 将DataType类型值转化为字符串表达。 使用该接口需要包含type_utils.h头文件。 #include "graph/utils/type_utils.h" | const DataType &data_type | 转换后的DataType字符串，AscendString类型。 | 无 |
| AscendStringToDataType | 将DataType字符串表达转化为DataType类型值。 使用该接口需要包含type_utils.h头文件。 #include "graph/utils/type_utils.h" | const AscendString &str | 输入合法时，返回转换后的DataType enum值，枚举定义请参考3.38 DataType；输 入不合法时，返回DT_UNDEFINED并打印报错日志。 | 无 |
| FormatToAscendString | 将Format类型值转化为字符串表达。 使用该接口需要包含type_utils.h头文件。 #include "graph/utils/type_utils.h" | const Format &format | 转换后的Format字符串，AscendString类型。 | 无 |
| AscendStringToFormat | 将字符串转化为Format类型值。 使用该接口需要包含type_utils.h头文件。 #include "graph/utils/type_utils.h" | const AscendString &str | 输入合法时，返回转换后的Format enum值，枚举定义请参考3.39 Format；输入不 合法时，返回FORMAT_RESERVED，并打印报错信息。 | 无 |
| DataTypeToSerialString | 将DataType类型值转化为字符串表达。 从GCC 5.1版本开始，libstdc++为了更好的实现C++11规范，更改了std::string和 std::list的一些接口，导致新老版本ABI不兼容。所以推荐使用3.20.1 DataTypeToAscendString替代本接口。 使用该接口需要包含type_utils.h头文件。 #include "graph/utils/type_utils.h" | const DataType data_type | 转换后的DataType字符串。 | 无 |
| SerialStringToDataType | 将DataType字符串表达转化为DataType类型值。 从GCC 5.1版本开始，libstdc++为了更好的实现C++11规范，更改了std::string和 std::list的一些接口，导致新老版本ABI不兼容。所以推荐使用3.20.2 AscendStringToDataType替代本接口。 使用该接口需要包含type_utils.h头文件。 #include "graph/utils/type_utils.h" | const std::string &str | 输入合法时，返回转换后的DataType enum值，枚举定义请参考3.38 DataType；输 入不合法时，返回DT_UNDEFINED并打印报错日志。 | 无 |
| FormatToSerialString | 将Format类型值转化为字符串表达。 从GCC 5.1版本开始，libstdc++为了更好的实现C++11规范，更改了std::string和 std::list的一些接口，导致新老版本ABI不兼容。所以推荐使用3.20.3 FormatToAscendString替代本接口。 使用该接口需要包含type_utils.h头文件。 #include "graph/utils/type_utils.h" | const Format format | 转换后的Format字符串。 | 无 |
| SerialStringToFormat | 将字符串转化为Format类型值。 从GCC 5.1版本开始，libstdc++为了更好的实现C++11规范，更改了std::string和 std::list的一些接口，导致新老版本ABI不兼容。所以推荐使用3.20.4 AscendStringToFormat替代本接口。 使用该接口需要包含type_utils.h头文件。 #include "graph/utils/type_utils.h" | const std::string &str | 输入合法时，返回转换后的Format enum值，枚举定义请参考3.39 Format；输入不 合法时，返回FORMAT_RESERVED，并打印报错信息。 | 无 |
| DataFormatToFormat | 将数据格式字符串转化为Format类型值。 使用该接口需要包含type_utils.h头文件。 #include "graph/utils/type_utils.h" | const AscendString &str<br>const std::string &str | 输入合法时，返回转换后的Format enum值，枚举定义请参考3.39 Format，仅支持 部分格式，详见约束说明；输入不合法时，返回FORMAT_RESERVED，并打印报错信 息。 | 只支持以下几种格式： "NCHW": FORMAT_NCHW "NHWC": FORMAT_NHWC "NDHWC": FORMAT_NDHWC "NCDHW": FORMAT_NCDHW "ND": FORMAT_ND |
| GetDataTypeLength | 获取数据类型所占内存大小。 使用该接口需要包含type_utils.h头文件。 #include "graph/utils/type_utils.h" | const ge::DataType data_type, uint32_t &length | 获取成功时返回true；data_type不支持时返回false。 | 无 |

> 共提取 API 条目：524
