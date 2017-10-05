There are not many informations in mapconfig needed to show a Giants build-in storage in WebStats. 

## vehicle.xml:

	<onCreateLoadedObject saveId="Storage_storage1">
		<node fillType="wheat" fillLevel="213713.765625" />
		<node fillType="barley" fillLevel="184995.6875" />
		<node fillType="rape" fillLevel="1195.9365234375" />
		... and so on ...
	</onCreateLoadedObject>
## mapconfig.php:

	$mapconfig = array_merge ( $mapconfig, array (
		'Storage_storage1' => array (
				'locationType' => 'storage',
				'position' => '210 0 120' 
		),
	);
* _saveId_ in _vehicle.xml_ must be the array key in _mapconfig.php_.
* _locationType_ marks this location as storage.
* _position_ holds the [[coordinates|Coordinates]] of this loaction in format X Y Z. The Y coordinate is not evaluated.


