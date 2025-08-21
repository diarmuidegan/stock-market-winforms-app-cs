private Market? SetupMarket()

` `{

`     `// Create a Market instance and add stock listings

`     `Market market = new Market();

`     `market.AddStock("CRH", 55.0);

`     `market.AddStock("RYA", 17.2);

`     `market.AddStock("KRY", 90.5);

`     `market.AddStock("DCC", 58.75);

`     `market.AddStock("FLTR", 155.4);

`     `market.AddStock("GLB", 13.9);

`     `market.AddStock("AIBG", 4.35);

`     `market.AddStock("BKIR", 6.85);

`     `market.AddStock("ORQ", 3.5);

`     `market.AddStock("KRP", 5.25);

`     `return market;

` `}

` `private List<User>? SetupUsers()

` `{

`     `// Create users with assigned portfolios

`     `List<User> users = new List<User>

`     `{

`         `new User("Seán O'Connor", 1678.71, new Portfolio(new Dictionary<string, int>

`         `{

`             `["AIBG"] = 4,

`             `["CRH"] = 14,

`             `["KRY"] = 6,

`         `})),

`         `new User("Liam Murphy", 255.48, new Portfolio(new Dictionary<string, int>

`         `{

`             `["AIBG"] = 13,

`             `["GLB"] = 7,

`             `["CRH"] = 19,

`         `})),

`         `new User("Ciara Lynch", 900.57, new Portfolio(new Dictionary<string, int>

`         `{

`             `["RYA"] = 15,

`             `["ORQ"] = 8,

`             `["CRH"] = 17,

`         `})),

`         `new User("Orla Gallagher", 146.18, new Portfolio(new Dictionary<string, int>

`         `{

`             `["AIBG"] = 4,

`             `["FLTR"] = 7,

`             `["ORQ"] = 2,

`             `["CRH"] = 20,

`             `["RYA"] = 9,

`         `})),

`         `new User("Seán Gallagher", 67.11, new Portfolio(new Dictionary<string, int>

`         `{

`             `["DCC"] = 20,

`             `["GLB"] = 19,

`             `["KRP"] = 9,

`             `["CRH"] = 17,

`         `})),

`     `};

`     `return users;

` `}

` `private List<Stock>? SetupStocks()

` `{

`     `// Create a list of stocks from the Irish Stock Exchange

`     `List<Stock> stocks = new List<Stock>

`     `{

`         `new Stock("CRH", "CRH plc", "Construction & Materials"),

`         `new Stock("RYA", "Ryanair Holdings plc", "Airlines & Travel"),

`         `new Stock("KRY", "Kerry Group plc", "Food & Beverages"),

`         `new Stock("DCC", "DCC plc", "Energy & Distribution"),

`         `new Stock("FLTR", "Flutter Entertainment plc", "Online Betting & Gaming"),

`         `new Stock("GLB", "Glanbia plc", "Food & Nutrition"),

`         `new Stock("AIBG", "AIB Group plc", "Banking & Finance"),

`         `new Stock("BKIR", "Bank of Ireland Group plc", "Banking & Finance"),

`         `new Stock("ORQ", "Origin Enterprises plc", "Agriculture & Chemicals"),

`         `new Stock("KRP", "Kenmare Resources plc", "Mining & Natural Resources")

`     `};

`     `return stocks;

` `}
