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

##### Controllerでの受け取り

	if (isset($this->params['named']['category_id'])) {
		$conditions['FaqQuestion.category_id'] = $this->params['named']['category_id'];
	}


### <u>コンテンツ登録時のカテゴリーの設定</u>

#### 利用方法

##### Componentの設定

	public $components = array(
		'Categories.Categories',
	);

##### Viewの設定

	<?php echo $this->Category->select('FaqQuestion.category_id', array('empty' => true)); ?>


### <u>ブロック削除時にカテゴリー削除</u>

後で記述
