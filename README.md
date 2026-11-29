# Jana's Flowers

Website for Jana's Flowers, Damdinsuren St, Carrefour 1st floor. Runs on GitHub Pages with no build step.

## Files
- `index.html` is the page. You normally never need to touch it.
- `data.json` holds the shop info and the product list. This is the file to edit.
- `flowers.html` is the flower meanings page, and `flowers.json` holds the text for each flower.
- `bouquet.html` is the Virtual Bouquet Builder. It needs no data file.
- `images/` holds product photos.

## Add a product
1. Upload the photo into the `images/` folder (Add file > Upload files). Keep the name simple, like `rose-bouquet.jpg`.
2. Open `data.json`, click the pencil icon, and add a block inside `"products": [ ... ]`. Separate blocks with a comma:

```json
{
  "cat": "bouquet",
  "nameMn": "Сарнайн баглаа",
  "nameEn": "Rose bouquet",
  "descMn": "11 ширхэг улаан сарнай",
  "descEn": "11 red roses",
  "price": "45000",
  "status": "",
  "img": "images/rose-bouquet.jpg"
}
```

- `cat` is one of `bouquet`, `plant`, `jewelry`, `tech`.
- `status` is empty for in stock, `made` for made to order, `out` for sold out.
- `price` can be a number like `45000` or text like `25,000₮-өөс`.
- `img` is optional. Without it the card shows a simple icon.
- English fields are optional.

3. Click **Commit changes**. The site updates in about a minute.

## Change shop info
Edit the `"shop"` part of `data.json` (phone, hours, addresses, Facebook link). The Facebook link must start with `https://`.

## Mongolian quick steps (Монголоор)
1. Зургаа `images` хавтас руу оруулна.
2. `data.json` файлыг нээж, харандааны дүрс дээр дарна.
3. Дээрх жишээгээр шинэ бүтээгдэхүүнээ `"products"` дотор нэмнэ. Бүтээгдэхүүн хоорондоо таслалаар тусгаарлагдана.
4. **Commit changes** дарна. Ойролцоогоор минутын дараа сайт шинэчлэгдэнэ.

## Flower meanings page
Every flower is one block in `flowers.json`: names, meaning, story, best occasions, care tips and (optionally) color meanings. Edit the text there the same way as `data.json`.

To use a real photo instead of the drawing, upload the photo into `images/` and set `"img": "images/rose.jpg"` for that flower. Leave `"img": ""` to keep the drawing.

Links to a single flower work too, for example `https://trapsoul07.github.io/janas-flowers/flowers.html#tulip`. The ids are: rose, tulip, sunflower, lily, daisy, peony, carnation, lavender, chrysanthemum, gerbera.

## FAQ
The questions on the home page come from `"faq"` in `data.json`. Each block has `qMn`/`qEn` (question) and `aMn`/`aEn` (answer). English is optional. In answers, `{phone}`, `{hours}` and `{addr}` are filled in from the `"shop"` part automatically, so they never go out of date. Delete a block to remove a question; add a block (with a comma between blocks) to add one. The chat assistant reads the English version of these answers too.

## AI chat assistant
A chat button appears on every page once `"chatUrl"` in `data.json` is filled in. While it is empty (`""`) the button stays hidden, so nothing changes for visitors. The assistant answers questions about flowers, meanings, care and the shop. It reads `data.json` and `flowers.json`, so updating those updates what it knows. It cannot take orders or payments; it sends people to the phone number, Facebook or the bouquet builder.

It needs a small proxy to keep the API key secret. Setup steps are in `worker/README.md`.

## Bouquet builder
`bouquet.html` lets customers drag flowers into a bouquet, choose the wrapping paper and ribbon, save a picture, and copy or send the order text. The bouquet is kept on the customer's own device. The "Send on Facebook" button uses the Facebook link from `data.json`.
