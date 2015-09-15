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

### <u>カテゴリー絞込み</u>

#### 利用方法

##### Componentの設定

	public $components = array(
		'Categories.Categories',
	);

##### Viewの設定（[Bootstrapドロップダウンリスト](http://getbootstrap.com/components/#dropdowns)）

	<?php echo $this->Category->dropDownToggle(array(
			'empty' => true,
			'displayMenu' => true,
		)); ?>

	※displayMenu => false に設定すると<button>及び<ul>タグは出力しない。（<li>タグのみ出力）

### <u>コンテンツ登録時のカテゴリーの設定</u>



### <u>ブロック削除時にカテゴリー削除</u>