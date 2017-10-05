There are 2 kind of factories. Some produces pallets, some not. In the vehicles.xml is no different between both factory types:

## vehicle.xml 1:
This factory has a storage.

	<onCreateLoadedObject saveId="FabrikScript_KraftFutterHerstellung">
		<Rohstoff Name="Stroh" Lvl="221010.046875"/>
		<Rohstoff Name="Silage" Lvl="0"/>
		<Rohstoff Name="Gras" Lvl="74999.9921875"/>
		<Produkt Name="Mischfutter" Lvl="0" isAutomaticFilling="true"/>
	</onCreateLoadedObject>
## vehicle.xml 2:
This factory produces pallets wich is not recognizable if the productname does not contain "palette" or something similar.

	<onCreateLoadedObject saveId="FabrikScript_RoggenMehlfabrik">
		<Rohstoff Name="Tip_RSrye" Lvl="284166.71842448"/>
		<Produkt Name="mehlpalette" Lvl="1041.6666666667"/>
	</onCreateLoadedObject>

## mapconfig.php for factories without pallets:

	$mapconfig = array_merge ( $mapconfig, array (
		'FabrikScript_KraftFutterHerstellung' => array (
				'locationType' => 'FabrikScript',
				'ProdPerHour' => 60000,
				'position' => '578 0 -208',
				'showInProduction' => true,
				'input' => array (
						'Stroh' => array (
								'capacity' => 300000,
								'factor' => 0.3,
								'fillTypes' => 'straw',
								'showInStorage' => false 
						),
						'Silage' => array (
								'capacity' => 300000,
								'factor' => 0.4,
								'fillTypes' => 'silage',
								'showInStorage' => false 
						),
						'Gras' => array (
								'capacity' => 300000,
								'factor' => 0.3,
								'fillTypes' => 'grass_windrow dryGrass_windrow',
								'showInStorage' => false 
						) 
				),
				'output' => array (
						'Mischfutter' => array (
								'capacity' => 300000,
								'factor' => 1,
								'fillType' => 'forage',
								'showInStorage' => true 
						) 
				) 
		),
	);