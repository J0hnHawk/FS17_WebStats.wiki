`$mapconfig = array_merge ( $mapconfig, array ( `
       `'FabrikScript_Schweinefutterstation' => array(`
            `'ProdPerHour' => 30000,`
            `'position' => '200 0 350',`
            `'showInProduction' => true,`
            `'rawMaterial' => array(`
                `'Getreide' => array(`
                    `'capacity' => 100000,`
                    `'factor' => 0.6,`
                    `'fillTypes' => 'wheat barley maize oat rye',`
                    `'showInStorage' => false`
                `),`
                `'Raps Sonnenblume Soja' => array(`
                    `'capacity' => 100000,`
                    `'factor' => 0.3,`
                    `'fillTypes' => 'rape sunflower soybean',`
                    `'showInStorage' => false`
                `),`
                `'Erdfruechten' => array(`
                    `'capacity' => 100000,`
                    `'factor' => 0.1,`
                    `'fillTypes' => 'potato sugarBeet',`
                    `'showInStorage' => false`
                `)`
            `),`
            `'product' => array(`
                `'Schweinefutter' => array(`
                    `'capacity' => 250000,`
                    `'factor' => 0.935,`
                    `'fillType' => 'pigFood',`
                    `'showInStorage' => true`
                `)`
            `)`
        `),`
`);`