	<onCreateLoadedObject saveId="FabrikScript_KraftFutterHerstellung">
		<Rohstoff Name="Stroh" Lvl="221010.046875"/>
		<Rohstoff Name="Silage" Lvl="0"/>
		<Rohstoff Name="Gras" Lvl="74999.9921875"/>
		<Produkt Name="Mischfutter" Lvl="0" isAutomaticFilling="true"/>
	</onCreateLoadedObject>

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