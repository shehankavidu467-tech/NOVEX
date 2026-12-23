Request
products_js = r'''/* ============================================================
   NOVEX — Product Catalog (LKR pricing)
   Structured for future database integration (REST/DB-ready
   field naming: id, sku, category, name, price, compareAt...)
   ============================================================ */
const IMG = (id) => `https://images.unsplash.com/${id}?q=80&w=900&auto=format&fit=crop`;

const NOVEX_PRODUCTS = [
  /* ---- T-Shirts ---- */
  { id:1,  sku:'NVX-TS-001', category:'T-Shirts', name:'Essential Crew Tee', price:3450, compareAt:null, badge:'bestseller',
    colors:[{n:'Jet Black',h:'#111111'},{n:'Pure White',h:'#f4f4f4'},{n:'Charcoal',h:'#4a4a4a'}], sizes:['S','M','L','XL','XXL'],
    desc:'A refined everyday essential cut from 220 GSM combed cotton with a clean crew neckline and NOVEX tailoring precision.',
    img:IMG('photo-1521572163474-6864f9cf17ab'), gallery:['photo-1521572163474-6864f9cf17ab','photo-1618354691373-d851c5c3a990','photo-1620799140408-edc6dcb6d633'] },
  { id:2,  sku:'NVX-TS-002', category:'T-Shirts', name:'Premium Heavyweight Tee', price:4200, compareAt:null, badge:null,
    colors:[{n:'Charcoal',h:'#4a4a4a'},{n:'Jet Black',h:'#111111'}], sizes:['S','M','L','XL','XXL'],
    desc:'Structured 260 GSM heavyweight jersey with a boxy drape. Garment-dyed for a lived-in luxury finish.',
    img:IMG('photo-1617137968427-85924c800a22'), gallery:['photo-1617137968427-85924c800a22','photo-1521572163474-6864f9cf17ab','photo-1620012253295-c15cc3e65df4'] },
  { id:3,  sku:'NVX-TS-003', category:'T-Shirts', name:'NOVEX Monogram Tee', price:3950, compareAt:4900, badge:'sale',
    colors:[{n:'Pure White',h:'#f4f4f4'},{n:'Jet Black',h:'#111111'}], sizes:['S','M','L','XL','XXL'],
    desc:'Signature tonal monogram embroidery on breathable Supima cotton. Understated branding, unmistakable presence.',
    img:IMG('photo-1620012253295-c15cc3e65df4'), gallery:['photo-1620012253295-c15cc3e65df4','photo-1523381210434-271e8be1f52b','photo-1618354691373-d851c5c3a990'] },

  /* ---- Oversized T-Shirts ---- */
  { id:4,  sku:'NVX-OS-001', category:'Oversized T-Shirts', name:'NOVEX Drop-Shoulder Oversized Tee', price:4800, compareAt:null, badge:'new',
    colors:[{n:'Jet Black',h:'#111111'},{n:'Ash Grey',h:'#9a9a9a'},{n:'Pure White',h:'#f4f4f4'}], sizes:['S','M','L','XL','XXL'],
    desc:'Relaxed drop-shoulder silhouette in 240 GSM slub cotton. The cornerstone of the modern street-luxury wardrobe.',
    img:IMG('photo-1583743814966-8936f5b7be1a'), gallery:['photo-1583743814966-8936f5b7be1a','photo-1617137968427-85924c800a22','photo-1523381210434-271e8be1f52b'] },
  { id:5,  sku:'NVX-OS-002', category:'Oversized T-Shirts', name:'Street Oversized Graphic Tee', price:4500, compareAt:null, badge:null,
    colors:[{n:'Washed Black',h:'#2b2b2b'},{n:'Bone',h:'#e8e4d8'}], sizes:['S','M','L','XL','XXL'],
    desc:'Acid-washed oversized tee with abstract NOVEX artwork. Each piece carries a unique wash character.',
    img:IMG('photo-1503341504253-dff4815485f1'), gallery:['photo-1503341504253-dff4815485f1','photo-1552374196-1ab2a1c593e8','photo-1507003211169-0a1dd7228f2d'] },
  { id:6,  sku:'NVX-OS-003', category:'Oversized T-Shirts', name:'Boxy Fit Heavy Tee', price:4950, compareAt:5900, badge:'sale',
    colors:[{n:'Jet Black',h:'#111111'},{n:'Stone Grey',h:'#b8b5ae'}], sizes:['S','M','L','XL','XXL'],
    desc:'Cropped boxy cut with reinforced collar. Heavy drape, zero compromise — engineered for movement.',
    img:IMG('photo-1552374196-1ab2a1c593e8'), gallery:['photo-1552374196-1ab2a1c593e8','photo-1507003211169-0a1dd7228f2d','photo-1520975954732-35dd22299614'] },

  /* ---- Shirts ---- */
  { id:7,  sku:'NVX-SH-001', category:'Shirts', name:'Oxford Slim-Fit Shirt', price:6500, compareAt:null, badge:'bestseller',
    colors:[{n:'Sky Blue',h:'#a8c3d6'},{n:'Pure White',h:'#f4f4f4'},{n:'Navy',h:'#1c2331'}], sizes:['S','M','L','XL','XXL'],
    desc:'Brushed Oxford weave with a tailored slim cut. From boardroom to evening — effortless versatility.',
    img:IMG('photo-1596755094514-f87e34085b2c'), gallery:['photo-1596755094514-f87e34085b2c','photo-1602810318383-e386cc2a3ccf','photo-1611312449408-fcece27cdbb7'] },
  { id:8,  sku:'NVX-SH-002', category:'Shirts', name:'Linen Casual Shirt', price:7200, compareAt:null, badge:'new',
    colors:[{n:'Sand',h:'#d6c9ae'},{n:'White',h:'#f4f4f4'},{n:'Olive',h:'#6b6b4e'}], sizes:['S','M','L','XL','XXL'],
    desc:'100% European flax linen, pre-washed for softness. Breathable luxury built for tropical climates.',
    img:IMG('photo-1602810318383-e386cc2a3ccf'), gallery:['photo-1602810318383-e386cc2a3ccf','photo-1611312449408-fcece27cdbb7','photo-1596755094514-f87e34085b2c'] },
  { id:9,  sku:'NVX-SH-003', category:'Shirts', name:'Classic Evening White Shirt', price:6800, compareAt:null, badge:null,
    colors:[{n:'Pure White',h:'#f4f4f4'},{n:'Jet Black',h:'#111111'}], sizes:['S','M','L','XL','XXL'],
    desc:'Two-fold poplin with mother-of-pearl buttons. The definitive black-tie foundation piece.',
    img:IMG('photo-1611312449408-fcece27cdbb7'), gallery:['photo-1611312449408-fcece27cdbb7','photo-1596755094514-f87e34085b2c','photo-1520975954732-35dd22299614'] },

  /* ---- Hoodies ---- */
  { id:10, sku:'NVX-HD-001', category:'Hoodies', name:'NOVEX Signature Hoodie', price:7900, compareAt:null, badge:'bestseller',
    colors:[{n:'Jet Black',h:'#111111'},{n:'Heather Grey',h:'#8f8f8f'},{n:'Cream',h:'#efe9dd'}], sizes:['S','M','L','XL','XXL'],
    desc:'480 GSM loop-back fleece with embroidered NOVEX crest. Double-lined hood, ribbed side gussets.',
    img:IMG('photo-1556821840-3a63f95609a7'), gallery:['photo-1556821840-3a63f95609a7','photo-1578681994506-b8f463449011','photo-1617129770351-9d15b5d3a610'] },
  { id:11, sku:'NVX-HD-002', category:'Hoodies', name:'Heavyweight Street Hoodie', price:8500, compareAt:9900, badge:'sale',
    colors:[{n:'Washed Black',h:'#2b2b2b'},{n:'Ash',h:'#9a9a9a'}], sizes:['S','M','L','XL','XXL'],
    desc:'Oversized street cut in dense brushed fleece. Drop shoulders, kangaroo pocket, matte drawcords.',
    img:IMG('photo-1578681994506-b8f463449011'), gallery:['photo-1578681994506-b8f463449011','photo-1556821840-3a63f95609a7','photo-1617129770351-9d15b5d3a610'] },
  { id:12, sku:'NVX-HD-003', category:'Hoodies', name:'Full-Zip Premium Hoodie', price:8900, compareAt:null, badge:'new',
    colors:[{n:'Jet Black',h:'#111111'},{n:'Charcoal',h:'#4a4a4a'}], sizes:['S','M','L','XL','XXL'],
    desc:'Precision YKK-zip hoodie with bonded seams. Layer-ready, city-proof, unmistakably NOVEX.',
    img:IMG('photo-1617129770351-9d15b5d3a610'), gallery:['photo-1617129770351-9d15b5d3a610','photo-1556821840-3a63f95609a7','photo-1578681994506-b8f463449011'] },

  /* ---- Jackets ---- */
  { id:13, sku:'NVX-JK-001', category:'Jackets', name:'Biker Leather Jacket', price:18500, compareAt:22000, badge:'sale',
    colors:[{n:'Onyx Black',h:'#0d0d0d'},{n:'Deep Brown',h:'#3d2a1e'}], sizes:['S','M','L','XL','XXL'],
    desc:'Full-grain aniline leather with matte hardware. A lifetime investment in effortless edge.',
    img:IMG('photo-1551028719-00167b16eac5'), gallery:['photo-1551028719-00167b16eac5','photo-1591047139829-d91aecb6caea','photo-1520975954732-35dd22299614'] },
  { id:14, sku:'NVX-JK-002', category:'Jackets', name:'Aviator Bomber Jacket', price:12900, compareAt:null, badge:'bestseller',
    colors:[{n:'Olive',h:'#5a5c3f'},{n:'Jet Black',h:'#111111'}], sizes:['S','M','L','XL','XXL'],
    desc:'Satin-shell bomber with ribbed trims and utility pockets. Military heritage, modern minimalism.',
    img:IMG('photo-1591047139829-d91aecb6caea'), gallery:['photo-1591047139829-d91aecb6caea','photo-1551028719-00167b16eac5','photo-1520975954732-35dd22299614'] },
  { id:15, sku:'NVX-JK-003', category:'Jackets', name:'Denim Trucker Jacket', price:10500, compareAt:null, badge:null,
    colors:[{n:'Indigo',h:'#2b3a55'},{n:'Washed Black',h:'#2b2b2b'}], sizes:['S','M','L','XL','XXL'],
    desc:'14oz Japanese selvedge denim trucker, stone-washed. Ages beautifully with every wear.',
    img:IMG('photo-1520975954732-35dd22299614'), gallery:['photo-1520975954732-35dd22299614','photo-1591047139829-d91aecb6caea','photo-1488161628813-04466f872be2'] },

  /* ---- Jeans ---- */
  { id:16, sku:'NVX-JN-001', category:'Jeans', name:'Slim Fit Indigo Jeans', price:6900, compareAt:null, badge:'bestseller',
    colors:[{n:'Indigo',h:'#2b3a55'},{n:'Black',h:'#161616'}], sizes:['30','32','34','36','38'],
    desc:'Slim-taper silhouette in stretch selvedge denim. Five-pocket construction, hidden NOVEX rivet.',
    img:IMG('photo-1542272604-787c3835535d'), gallery:['photo-1542272604-787c3835535d','photo-1541099649105-f69ad21f3246','photo-1544441893-675973e31985'] },
  { id:17, sku:'NVX-JN-002', category:'Jeans', name:'Jet Black Skinny Jeans', price:6500, compareAt:null, badge:null,
    colors:[{n:'Jet Black',h:'#111111'}], sizes:['30','32','34','36','38'],
    desc:'Second-skin skinny fit with 4-way stretch. Stay-black dye technology resists fading.',
    img:IMG('photo-1544441893-675973e31985'), gallery:['photo-1544441893-675973e31985','photo-1542272604-787c3835535d','photo-1541099649105-f69ad21f3246'] },
  { id:18, sku:'NVX-JN-003', category:'Jeans', name:'Distressed Street Jeans', price:7400, compareAt:8600, badge:'sale',
    colors:[{n:'Light Wash',h:'#7a8aa8'},{n:'Mid Wash',h:'#4d5f7d'}], sizes:['30','32','34','36','38'],
    desc:'Hand-finished distressing with raw hems. Each pair is individually weathered by NOVEX artisans.',
    img:IMG('photo-1541099649105-f69ad21f3246'), gallery:['photo-1541099649105-f69ad21f3246','photo-1542272604-787c3835535d','photo-1544441893-675973e31985'] },

  /* ---- Trousers ---- */
  { id:19, sku:'NVX-TR-001', category:'Trousers', name:'Tailored Chino Trousers', price:5800, compareAt:null, badge:null,
    colors:[{n:'Khaki',h:'#b0a284'},{n:'Navy',h:'#1c2331'},{n:'Jet Black',h:'#111111'}], sizes:['30','32','34','36','38'],
    desc:'Garment-washed cotton twill chinos with a clean tapered leg. Smart-casual, perfected.',
    img:IMG('photo-1624378439575-d8705ad7ae80'), gallery:['photo-1624378439575-d8705ad7ae80','photo-1584865288642-42078afe6942','photo-1552902865-b72c031ac5ea'] },
  { id:20, sku:'NVX-TR-002', category:'Trousers', name:'Formal Dress Trousers', price:7900, compareAt:null, badge:'new',
    colors:[{n:'Charcoal',h:'#3c3c3c'},{n:'Jet Black',h:'#111111'}], sizes:['30','32','34','36','38'],
    desc:'Wool-blend tailored trousers with pick-stitched hems. Boardroom sharp, all-day comfort.',
    img:IMG('photo-1584865288642-42078afe6942'), gallery:['photo-1584865288642-42078afe6942','photo-1624378439575-d8705ad7ae80','photo-1552902865-b72c031ac5ea'] },
  { id:21, sku:'NVX-TR-003', category:'Trousers', name:'Utility Cargo Trousers', price:6200, compareAt:null, badge:null,
    colors:[{n:'Olive',h:'#5a5c3f'},{n:'Jet Black',h:'#111111'},{n:'Stone',h:'#b8b5ae'}], sizes:['30','32','34','36','38'],
    desc:'Six-pocket cargo silhouette in ripstop cotton. Utility details, luxury execution.',
    img:IMG('photo-1552902865-b72c031ac5ea'), gallery:['photo-1552902865-b72c031ac5ea','photo-1624378439575-d8705ad7ae80','photo-1584865288642-42078afe6942'] },

  /* ---- Shorts ---- */
  { id:22, sku:'NVX-ST-001', category:'Shorts', name:'Chino Casual Shorts', price:3900, compareAt:null, badge:null,
    colors:[{n:'Khaki',h:'#b0a284'},{n:'Navy',h:'#1c2331'},{n:'Jet Black',h:'#111111'}], sizes:['S','M','L','XL','XXL'],
    desc:'Above-knee chino shorts in breathable cotton twill. Elasticated back waist for ease.',
    img:IMG('photo-1591195853828-11db59a44f6b'), gallery:['photo-1591195853828-11db59a44f6b','photo-1565084888279-aca607ecce0c','photo-1552902865-b72c031ac5ea'] },
  { id:23, sku:'NVX-ST-002', category:'Shorts', name:'NOVEX Drawstring Shorts', price:3400, compareAt:4200, badge:'sale',
    colors:[{n:'Jet Black',h:'#111111'},{n:'Heather Grey',h:'#8f8f8f'}], sizes:['S','M','L','XL','XXL'],
    desc:'French-terry drawstring shorts with tonal NOVEX embroidery. Lounge-grade comfort.',
    img:IMG('photo-1565084888279-aca607ecce0c'), gallery:['photo-1565084888279-aca607ecce0c','photo-1591195853828-11db59a44f6b','photo-1556821840-3a63f95609a7'] },

  /* ---- Shoes ---- */
  { id:24, sku:'NVX-SH-004', category:'Shoes', name:'Classic Court White Sneakers', price:9500, compareAt:null, badge:'bestseller',
    colors:[{n:'White/Black',h:'#e8e8e8'},{n:'Triple White',h:'#f6f6f6'}], sizes:['UK 7','UK 8','UK 9','UK 10','UK 11'],
    desc:'Full-grain leather court sneakers with cushioned insoles. The minimalist staple, elevated.',
    img:IMG('photo-1549298916-b41d501d3772'), gallery:['photo-1549298916-b41d501d3772','photo-1595950653106-6c9ebd614d3a','photo-1560343090-f0409e92791a'] },
  { id:25, sku:'NVX-SH-005', category:'Shoes', name:'Leather Chelsea Boots', price:14900, compareAt:17500, badge:'sale',
    colors:[{n:'Onyx Black',h:'#0d0d0d'},{n:'Espresso',h:'#3d2a1e'}], sizes:['UK 7','UK 8','UK 9','UK 10','UK 11'],
    desc:'Hand-finished Chelsea boots with elastic side gores and stacked leather soles.',
    img:IMG('photo-1638247025967-b4e38f787b76'), gallery:['photo-1638247025967-b4e38f787b76','photo-1560343090-f0409e92791a','photo-1549298916-b41d501d3772'] },

  /* ---- Accessories ---- */
  { id:26, sku:'NVX-AC-001', category:'Accessories', name:'Minimal Leather Wallet', price:2950, compareAt:null, badge:'bestseller',
    colors:[{n:'Onyx Black',h:'#0d0d0d'},{n:'Tan',h:'#a9743f'}], sizes:['One Size'],
    desc:'Six-card bifold in vegetable-tanned leather, embossed with the NOVEX monogram.',
    img:IMG('photo-1627123424574-724758594e93'), gallery:['photo-1627123424574-724758594e93','photo-1553062407-98eeb64c6a62','photo-1524805444758-089113d48a6d'] },
  { id:27, sku:'NVX-AC-002', category:'Accessories', name:'Aviator Sunglasses', price:4200, compareAt:5200, badge:'sale',
    colors:[{n:'Gold/Black',h:'#b8963f'},{n:'Gunmetal',h:'#555555'}], sizes:['One Size'],
    desc:'Polarized aviators with stainless frames and UV400 lenses. Timeless, like your style.',
    img:IMG('photo-1572635196237-14b3f281503f'), gallery:['photo-1572635196237-14b3f281503f','photo-1511499767150-a48a237f0083','photo-1553062407-98eeb64c6a62'] },
  { id:28, sku:'NVX-AC-003', category:'Accessories', name:'NOVEX Chronograph Watch', price:12500, compareAt:null, badge:'new',
    colors:[{n:'Black Steel',h:'#1a1a1a'},{n:'Silver',h:'#c8c8c8'}], sizes:['One Size'],
    desc:'Precision chronograph in brushed 316L steel, sapphire-coated glass, 5ATM water resistance.',
    img:IMG('photo-1524805444758-089113d48a6d'), gallery:['photo-1524805444758-089113d48a6d','photo-1523173165255-f5be1189a108','photo-1627123424574-724758594e93'] },
];

const NOVEX_CATEGORIES = ['T-Shirts','Oversized T-Shirts','Shirts','Hoodies','Jackets','Jeans','Trousers','Shorts','Shoes','Accessories'];
'''
open(f'{base}/js/products.js','w').write(products_js)
print('products.js written:', len(products_js), 'chars,', products_js.count("sku:"), 'products')
