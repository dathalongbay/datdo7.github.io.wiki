search ->call( tìm call của rabbit mq
***
`$rpcClientData = $rabbitRPCClient->call(array(
                'message' => \Zend\Json\Json::encode(array(
                	'code' => $couponCode,
                	'product' => $request->getPost('product'),
                	'location' => $request->getPost('location'),
                	'is_egift' => ( ! empty($giftCode)) ? 1 : 0,
                	'phone' => $request->getPost('phone'),
                	'email' => $request->getPost('email'),
                	'total_price' => $request->getPost('total_price'),
                	'quantity' => $quantity,
                	'aid' => $_COOKIE['fosp_aid'],
                    'ip_address' => $ip
                )),
                'exchange' => $config['rabbitmq']['rpc']['coupon']['exchange']['coupon']
            ));
            $rpcClientData = \Zend\Json\Json::decode($rpcClientData, \Zend\Json\Json::TYPE_ARRAY);`

