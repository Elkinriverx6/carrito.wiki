<body>
	<div class="wrap">
	<h1 class="cart">Trendy Cart Widget</h1>
        <section id="example">
		<div class="content-grid">
            <form  >
                <fieldset>
                    <input type="hidden" name="cmd" value="_cart" />
                    <input type="hidden" name="add" value="1" />
                    <input type="hidden" name="business" value="" />
                    <input type="hidden" name="item_name" value="Unicorn" />
                    <input type="hidden" name="amount" value="6.00" />
                    <input type="hidden" name="discount_amount" value="1.00" />
                    <input type="hidden" name="currency_code" value="USD" />
                    <input type="hidden" name="return" value="" />
                    <input type="hidden" name="cancel_return" value="" />
                    <img src="images/2.jpg" alt="">
                     <p><a href="#">Producto 1</a></p>
					<ul>
                        <li> <del>s/6.00</del></li>
                        <li> <span>s/5.00</span></li>
                    </ul>
                    <input type="submit" name="submit" value="" class="button" />
                </fieldset>
            </form>
			</div>
			<div class="content-grid">
			  <form  >
                <fieldset>
                    <input type="hidden" name="cmd" value="_cart" />
                    <input type="hidden" name="add" value="1" />
                    
                    <input type="hidden" name="item_name" value="Producto 1" />
                    <input type="hidden" name="amount" value="5.00" />
                    <input type="hidden" name="discount_amount" value="1.00" />
                    <input type="hidden" name="currency_code" value="USD" />
                    <input type="hidden" name="return" value="" />
                    <input type="hidden" name="cancel_return" value="" />
                    <img src="images/4.jpg" alt="">
                      <p><a href="#">Suspendisse sed</a></p>
					<ul>
                        <li> <del>s/5.00</del></li>
                        <li> <span>s/4.00</span></li>
                    </ul>
                    <input type="submit" name="submit" value="" class="button" />
                </fieldset>
            </form>
		</div>
		<div class="content-grid">
			   <form  >
                <fieldset>
                    <input type="hidden" name="cmd" value="_cart" />
                    <input type="hidden" name="add" value="1" />
                    <input type="hidden" name="business" value="" />
                    <input type="hidden" name="item_name" value="Unicorn2" />
                    <input type="hidden" name="amount" value="2.00" />
                    <input type="hidden" name="discount_amount" value="1.00" />
                    <input type="hidden" name="currency_code" value="USD" />
                    <input type="hidden" name="return" value="" />
                    <input type="hidden" name="cancel_return" value="" />
                    <img src="images/3.jpg" alt="">
                     <p><a href="#">Suspendisse sed</a></p>
					<ul>
                        <li> <del>s/2.00</del></li>
                        <li> <span>s/1.00</span></li>
                    </ul>
                    <input type="submit" name="submit" value="" class="button" />
                </fieldset>
            </form>
		</div>
          <div class="clear"> </div>

           
     

    </section>
   
</div>

    <script src="js/jquery.js"></script>
    <script src="js/minicart.min.js"></script>
    <script>
        // Mini Cart
        paypal.minicart.render({
            action: ''
        });

        if (~window.location.search.indexOf('reset=true')) {
            paypal.minicart.reset();
        }
    </script>

   
</body>
