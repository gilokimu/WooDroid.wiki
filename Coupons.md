
# Create a coupon
``` kotlin
       val coupon = Coupon()
       coupon.code = code
       coupon.description = description

       woocommerce.CouponRepository().create(coupon).enqueue(object : Callback<Coupon> {
            override fun onResponse(call: Call<Coupon>, response: Response<Coupon>) {
                val couponResponse = response.body()
                stopShowingLoading()
                finish()
            }

            override fun onFailure(call: Call<Coupon>, t: Throwable) {
                stopShowingLoading()
            }
        })
```