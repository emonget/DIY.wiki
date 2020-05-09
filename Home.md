Welcome to the diy_robots wiki!

Graphviz:


	digraph "unix" {
		graph [	fontname = "Helvetica-Oblique",
			fontsize = 36,
			label = "\n\n\n\n My project",
			size = "12,12" ];
		node [	shape = polygon,
			sides = 4,
			distortion = "0.0",
			orientation = "0.0",
			skew = "0.0",
			color = white,
			style = filled,
			fontname = "Helvetica-Outline" ];
		Project [sides=9, color=salmon2];
	Bangood [sides=9, color=orange];
		NKON [sides=6, color=darkseagreen];
		Alibaba [sides=6, orientation=56, skew="0.3", color=yellow];
	DIY [sides=6, color=gray];
		

		
		Bangood -> Project [ label = "wheels + hex motor hub" ];
	Bangood -> Project [ label = "motors + drivers" ];
	Bangood -> Project [ label = "BMS, charge board" ];
		NKON -> Project [ label = "batt cells" ];
		Alibaba -> Project [ label = "solar panel" ];
	DIY-> Project [ label = "chassis" ]

