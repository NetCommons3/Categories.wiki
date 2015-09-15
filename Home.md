## カテゴリープラグインのガイドライン

カテゴリーに関するプラグイン。

### <u>カテゴリーの登録</u>

#### 利用方法

##### Componentの設定

	public $components = array(
		'Categories.CategoryEdit',
	);

##### Behaviorの設定

	public $actsAs = array(
		'Categories.Category',
	);

##### Viewの設定

	<?php echo $this->element('Categories.edit_form'); ?>

### <u>カテゴリーの削除</u>
