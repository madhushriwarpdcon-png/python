from uuid import uuid4
from phonepe.sdk.pg.payments.v2.standard_checkout_client import StandardCheckoutClient
from phonepe.sdk.pg.env import Env
from phonepe.sdk.pg.payments.v2.models.request.standard_checkout_pay_request import StandardCheckoutPayRequest
from phonepe.sdk.pg.common.models.request.meta_info import MetaInfo

# PhonePe credentials

client_id = "MADHUSHRI_25082512063231"
client_secret = "MTc5ZDQ5MDktOTgzNC00OGJjLTliNjAtMjFkN2QzYmU4YjYy"
client_version = 1

# Initialize PhonePe client
client = StandardCheckoutClient.get_instance(
    client_id=client_id,
    client_secret=client_secret,
    client_version=1,
    env=Env.SANDBOX,
    should_publish_events=False
)

# Create payment request
request = StandardCheckoutPayRequest.build_request(
    merchant_order_id=str(uuid4()),
    amount=10000,  # ₹100 in paise
    redirect_url="https://www.google.com",
    meta_info=MetaInfo(udf1="test")
)

# Send request
response = client.pay(request)

# Print checkout page URL
print("Checkout Page URL:", response.redirect_url)
print("Completed")

