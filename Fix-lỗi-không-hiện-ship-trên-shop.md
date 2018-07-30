<?php

namespace eCommerce\Controller;

use Helper\Alepay\Alepay;
use Zend\Session\Container;
use Zend\Mvc\MvcEvent;
use Zend\View\Model\ViewModel;
use Zend\Mvc\Controller\AbstractActionController;

class PaymentController extends AbstractActionController
{			
	public function paymentAction()
	{
		$serviceLocator = $this->getServiceLocator();
		$cart = $serviceLocator->get('Cart/Model/Cart');
		$cart = $cart->getProductToCart();
		if (empty($cart)) {
			return $this->redirect()->toRoute('ecommerce');
		}
		$retailer = $serviceLocator->get('eCommerce\Model\Retail');
        $retailers = $retailer->getRetailers();
        // push meta
        $renderer = $serviceLocator->get('Zend\View\Renderer\PhpRenderer');
        $renderer->headTitle('Mua sắm trực tuyến - Shop VnExpress');
        $renderer->headMeta()
                ->appendName('keywords', 'Mua sắm chất lượng, an toàn với các sản phẩm chính hãng giá tốt trên shop.vnexpress.net. Nhận ưu đãi và các khuyến mãi với số lượng giới hạn dành riêng cho độc giả của VnExpress..')
                ->appendName('description', 'Điện thoại, Máy tính bảng, Máy vi tính, Laptop, Máy ảnh, Máy quay phim, Phụ kiện công nghệ, Thiết bị công nghệ, Tai nghe, Loa, USB');		
        if ( ! empty($cart)) {
            $product = $serviceLocator->get('eCommerce/Model/Product');
            $products = array();
            $productChecks = array();
            $cartUnsetProduct = false;
            foreach ($cart as $retailerId => $retailer) {
                foreach ($retailer as $kc => $vc) {
                    if (isset($productChecks[$vc['product_id']])) {
                        $products[$kc] = $productChecks[$vc['product_id']];
                    } else {
						$prd = $product->getProductById($vc['product_id']);
						if ( ! empty($prd)) {
							$productChecks[$vc['product_id']] = $prd;
							$products[$kc] = $productChecks[$vc['product_id']];
						} else {
                            unset($cart[$retailerId][$kc]);
                            $cartUnsetProduct = true;
                        }
                    }
                }
            }
            if ($cartUnsetProduct) {
                $sessionCart = new Container('ecommerce_cart');
                $sessionCart->cart = $cart;
            }
//			echo '<pre>';
//			print_r($products);
//
//			$product_new = array();
//			foreach($products as $key=>$val){
//				if($val['category']['parent']['id'] == 27 || $val['category']['parent']['id'] == 44){
//					$attributes_get = $product->getSize($val['_id'], $val['category_id']);
//
//					if(!empty($attributes_get)){
//						$val['attributes'] = $attributes_get;
//					}
//				}
//				$product_new[$key] = $val;
//			}
//			$products = $product_new;
//			print_r($products);
//			die;
            if ( ! empty($products)) {
            	$arrCart = array();
				foreach($cart as $ca){
					foreach($ca as $c => $a){
						$arrCart[$c] = $a;
					}
				}
				$this->layout()->setVariables(array(
					'step' => 1,
					'cart' => $arrCart,
					'products' => $products,
					'arrRetailer' => $retailers,
					'action' => 'cart'
				));
                $viewModel = new ViewModel(array(
                    'cart' => $cart,
                    'products' => $products,
                    'retailers' => $retailers
                ));
            	if (DEVICE_ENV == 1) {
                    $viewModel->setTemplate('e-commerce/payment/m_payment.phtml');    
                } else {
                    $viewModel->setTemplate('e-commerce/payment/payment.phtml');
                }
                return $viewModel;
            }
        }
	}

    public function retailAction() {
    	$params = $this->params()->fromQuery();
    	$retailId = $this->params('id');
    	if ((int) $retailId == 0 && $retailId !== 'all') {
    		return $this->redirect()->toRoute('ecommerce');
    	}
    	$serviceLocator = $this->getServiceLocator();		
		$locationModel = $serviceLocator->get('eCommerce\Model\Location');							
        $modelcart = $serviceLocator->get('Cart/Model/Cart');
		$retaiterModel = $serviceLocator->get('eCommerce\Model\Retail');
		$arrRetailer = $retaiterModel->getRetailers();
		$dataCart = $modelcart->getProductToCart();
		if ((int) $retailId > 0) {
			$dataCart = $dataCart[$retailId];
		} elseif ($retailId == 'all') {
			if ( ! empty($dataCart)) {
				$dataCartTmp = array();
				foreach ($dataCart as $key => $value) {
					$dataCartTmp = array_merge($dataCartTmp, $value);
				}
			}
			$dataCart = $dataCartTmp;
		}
		if (empty($dataCart)) {
			return $this->redirect()->toRoute('ecommerce');
		}
		$products = array();
		$totalquantity = 0;
		// quangkh
		$priceCartTotal = 0;
		if ( ! empty($dataCart)) {
			$product = $serviceLocator->get('eCommerce/Model/Product');
			$redis = $this->getServiceLocator()->get('Connection\Redis');
			$productChecks = array();
			foreach ($dataCart as $kc => $vc) {	
				$totalquantity = $totalquantity + $vc['product_quantity'];
				if (isset($productChecks[$vc['product_id']])) {
					$products[$kc] = $productChecks[$vc['product_id']];
				} else {
					$prd = $product->getProductById($vc['product_id']);

					$retail = $redis->get('retailer_rd_' . $prd['retailer_id']);
					$prd['retailer_name'] = trim($retail['name']);					
	                $productChecks[$vc['product_id']] = $prd;
					$products[$kc] = $productChecks[$vc['product_id']];

					// quangkh ---------
					$price = (int) $prd['price_core'][$vc['product_type']];
					$priceSell = (int) $prd['price_sell'][$vc['product_type']];
					$productQty = (int) $vc['product_quantity'];
					$priceProductToTal = ($priceSell > 0) ? $productQty * $priceSell : $productQty * $price;
					$priceCartTotal += $priceProductToTal;
					// -------------
				}
			}
		}

		//ban live khong can
		/*$product_new = array();
		foreach($products as $key=>$val){
			if($val['category']['parent']['id'] == 27 || $val['category']['parent']['id'] == 44){
				$attributes_get = $product->getSize($val['_id'], $val['category_id']);

				if(!empty($attributes_get)){
					$val['attributes'] = $attributes_get;
				}
			}
			$product_new[$key] = $val;
		}
		$products = $product_new;*/

		// nếu đăng nhập myvne lấy profiles từ myvne
		$sessionUser = $this->pluginHelper()->checkUser($redirect = false);
		
		$user = $this->getServiceLocator()->get('User\Model\User');
		if ($sessionUser['user_id']) {									
			$dataProfile = $user->getUserById($sessionUser['user_id']);
			$location = $serviceLocator->get('eCommerce\Model\Location');
			if ((int) $dataProfile['location_district_id'] > 0) {
				$district = $location->getLocationListsByCity(array('parent' => $dataProfile['location_city_id']));
				$district = ($district[$dataProfile['location_district_id']]) ? $district[$dataProfile['location_district_id']] : '';
				// quangkh
				$dataProfile['district'] = $district['name'];
				if ( ! empty($district)) {
					// quangkh
//					$dataProfile['address'] .= ', ' . $district['name'];
					$dataProfile['ghn_district_code'] = $district['ghn_district_code'];
				}
			}	
			if ((int) $dataProfile['location_city_id'] > 0) {
				$city = $location->getLocationListsByCity(array('parent' => 0));
				$city = ($city[$dataProfile['location_city_id']]) ? $city[$dataProfile['location_city_id']]['name'] : '';
				// quangkh
				$dataProfile['city'] = $city;
				if ( ! empty($city)) {
					// quangkh
//					$dataProfile['address'] .= ', ' . $city;
				}
			}		
		} else {
			//profiles thanh toán không cần đăng nhập
			$session = new Container('user_nologin');
			$dataProfile = $session->offsetGet('item');					
		}
		// get location 
		$locations['city'] = $locationModel->getLocationListsByCity(array('parent' => 0));		
		ksort($locations['city']);
		$locationFirstCity = current($locations['city']);
		if ($dataProfile['location_city_id']) {
			$city_id = $dataProfile['location_city_id'];	
		} else {
			$city_id = $locationFirstCity['_id'];	
		}
		$locations['district'] = $locationModel->getLocationListsByCity(array('parent' => $city_id));
		ksort($locations['district']);
		// Lấy coupon nếu có
		$coupons = array();
		$sessionCoupon = new Container('ecommerce_coupon');
		if (isset($params['coupon']) && $params['coupon'] == 'clear') {
			$sessionCoupon->coupons = '';
		} else {
			$coupons = $sessionCoupon->coupons;
		}
		// push meta
        $renderer = $this->getServiceLocator()->get('Zend\View\Renderer\PhpRenderer');
        $renderer->headTitle('Mua sắm trực tuyến - Shop VnExpress');
        $renderer->headMeta()
                ->appendName('keywords', 'Mua sắm chất lượng, an toàn với các sản phẩm chính hãng giá tốt trên shop.vnexpress.net. Nhận ưu đãi và các khuyến mãi với số lượng giới hạn dành riêng cho độc giả của VnExpress..')
                ->appendName('description', 'Điện thoại, Máy tính bảng, Máy vi tính, Laptop, Máy ảnh, Máy quay phim, Phụ kiện công nghệ, Thiết bị công nghệ, Tai nghe, Loa, USB');		

        $this->layout()->setVariables(array(
            'step' => 2,
			'products' => $products,
			'arrRetailer' => $arrRetailer,
			'cart' => $dataCart,
			'action' => 'checkout'
        ));
        //Ronalbag
        $count_ronalbag = (int)$this->getServiceLocator()->get('Connection\Redis')->get('count_ronalbag');
        // $count_quatang = (int)$this->getServiceLocator()->get('Connection\Redis')->get('count_quatang_20_11');
        // $qt_kem = 100 -  $count_quatang;
		return new ViewModel(array(
            'locations' 	=> $locations,
			'dataProfile'  	=> $dataProfile,
			'cart'			=> $dataCart,
			'products'		=> $products,
			'totalquantity' => $totalquantity,
			'retailId' 		=> $retailId,
			'action' 		=> 'retail',
			'coupons'		=> $coupons,
			'count_ronalbag' => $count_ronalbag,
			'priceCartTotal_temp' => $priceCartTotal, // quangkh
			// 'qt_kem' 		=> $qt_kem 
        ));
    }
		
	/**
     * Add danh sách Thông tin địa chỉ thanh toán bước 2
     * @author duandm   
	 * click vào giao hàng đến địa chỉ này action tới insertPayProfilesAction
     */
	public function insertPayProfilesAction()
	{			
		$request = $this->getRequest();
        $response = $this->getResponse();		
		if ($request->isXmlHttpRequest() && $request->isPost()) {	
			$requestData = $request->getPost();
			$serviceLocator = $this->getServiceLocator();
			$modelPayment = $serviceLocator->get('eCommerce/Model/Payment');
			$checkId = (int)$requestData->get('checkId');// check chọn địa chỉ thanh toán			
			$session = new Container('user_nologin');
			$values = array();
			if ($checkId > 0 ) {
				// Lựa chọn 1 địa chỉ có sẵn để thanh toán
				$result = $modelPayment->getAddressById(array('id' => $checkId));
				if($result){
					$error  = 1;
					$values['email'] 	= $result['email'];
					$values['fullname'] = $result['fullname'];
					$values['address'] 	= $result['address'];
					$values['phone']	= $result['phone']; 			
					$values['district']	= $result['district']; 			
					$values['city']	= 	  $result['city']; 
					$values['userIdMyvne']	= $result['userIdMyvne'];				
				}							
			} else {
				//Thêm mới bổ sung địa chỉ thanh toán
				$city = mb_substr(strip_tags($requestData->get('city')),0, 50, 'UTF-8');
				$district = mb_substr(strip_tags($requestData->get('district')),0, 50, 'UTF-8');
				$list_address = mb_substr(strip_tags($requestData->get('txtaddress')),0, 200, 'UTF-8');
				$email = mb_substr(strip_tags($requestData->get('txtEmail')),0, 100, 'UTF-8');
				$fullname = mb_substr(strip_tags($requestData->get('txtName')),0, 100, 'UTF-8');
				$phone = mb_substr(strip_tags($requestData->get('txtmobile')),0, 15, 'UTF-8');
				// lưu lại thông tin profiles session bước 2					
				if ($email && $fullname && $phone) {					
					$values['email'] 	= $email;
					$values['fullname'] = $fullname;
					$values['address'] 	= $list_address;
					$values['phone']	= $phone; 			
					$values['district']	= $district; 			
					$values['city']	= $city;
					$error  = 1;
				}
				$sessionUser = $this->pluginHelper()->checkUser($redirect = false);			
				$values['userIdMyvne']	= $sessionUser['user_myvne_id'];				
				if ($sessionUser['user_id'] && $sessionUser['user_email'] && $sessionUser['user_fullname']) {	
					//Nếu đăng nhập myvne, insert thông tin địa chỉ bổ sung											
					$paramsAddress = array(
						'city'			=> $city,
						'district'		=> $district,
						'address' 		=> $list_address,
						'fullname' 		=> $fullname,  		
						'email' 		=> $email,  		
						'phone' 		=> $phone, 
						'userId' 		=> $sessionUser['user_id'],
						'userIdMyvne'	=> $sessionUser['user_myvne_id']
					);
					$config = $this->getServiceLocator()->get('Config');
					$rabbitRPCClient 		= $this->getServiceLocator()->get('Connection\RabbitMQRPCClient');					
					$rpcClientData = $rabbitRPCClient->call(array(
						'message' => \Zend\Json\Json::encode($paramsAddress),
						'exchange' => $config['rabbitmq']['rpc']['payment']['insertAddressUser']
					));		
					
					$rpcClientData = \Zend\Json\Json::decode($rpcClientData, \Zend\Json\Json::TYPE_ARRAY);
					
					// nạp lại cache
					$result = $modelPayment->getAddressByUserId(array('userId' => $sessionUser['user_id'],'repair' => 1));
					$error  = 1;
				}
			}		
			$session->item = $values;					
			$response->setStatusCode(200);							
				$response->setContent(\Zend\Json\Json::encode(array(
					'error' => $error,
					'message' => 'OK'
			)));		
		} else {
			$response->setContent(\Zend\Json\Json::encode(array(
				'error' => 2,
				'message' => 'error',
				'result' =>''
			)));
		}	
		$response->getHeaders()->addHeaderLine('Content-Type', 'application/json');
		return $response;	
	}
	
	/**
     * add thêm bổ sung thông tin địa chỉ
     * @author duandm     
     */
	public function addAdressAction()
	{			
		$request = $this->getRequest();
        $response = $this->getResponse();		
		$requestData = $request->getPost();			
		if($request->isXmlHttpRequest()) 					
		{		    
			$serviceLocator = $this->getServiceLocator();		
			$locationModel = $serviceLocator->get('eCommerce\Model\Location');
			$request = $this->getRequest();			
			$requestData = $request->getPost();	
			$data_add = (int)$requestData->get('id');
			// get location 
			$locations['city'] = $locationModel->getLocationListsByCity(array('parent' => 0));		
			ksort($locations['city']);
			$locationFirstCity = current($locations['city']);
			$locations['district'] = $locationModel->getLocationListsByCity(array('parent' => $locationFirstCity['_id']));
			ksort($locations['district']);			
			$viewModel = new ViewModel();
			$viewModel->setTemplate('e-commerce/payment/add_address.phtml');
			$viewRender = $serviceLocator->get('ViewRenderer');
			$viewModel->setVariables(array(
				'locations' => $locations,
				'data_add' => $data_add + 1
			));
			$result = $viewRender->render($viewModel);											
			$response->setStatusCode(200);							
			$response->setContent(\Zend\Json\Json::encode(array(
				'error' => 1,
				'message' => 'OK',
				'result' => $result,
				'data_add_max' => 10,
				'data_add' => $data_add + 1
			)));									
		}
		else
		{
			$response->setContent(\Zend\Json\Json::encode(array(
				'error' => 2,
				'message' => 'error'
			)));
		}	
		$response->getHeaders()->addHeaderLine('Content-Type', 'application/json');
		return $response;	
	}
	
	/**
     * Bước 3 Thanh toán
     * @author duandm 
     * @author vinhlq9 : Bổ sung thêm thanh toán theo từng retailer    
     */
	public function orderAction()
    {
    	$retailId = (int) $this->params('id');			
		$checkLogin = false;
		// nếu đăng nhập myvne lấy profiles từ myvne
		$sessionUser = $this->pluginHelper()->checkUser($redirect = false);			
		$session = new Container('user_nologin');
		$dataProfile = $session->offsetGet('item');
		$serviceLocator = $this->getServiceLocator();
        $modelcart = $serviceLocator->get('Cart/Model/Cart');		
		$dataCart = $modelcart->getProductToCart();		
		$dataCart = $dataCart[$retailId];
		if (empty($sessionUser['user_id']) && empty($dataCart)) {					
			$checkLogin = true;			
		} else {			
			if (empty($dataProfile)) {
				$checkLogin = true;
			}
		}
		
		if ($checkLogin == true) {
			return $this->redirect()->toRoute('ecommerce_payment', array('action' => 'retail', 'id' => $retailId));
		}				 
		
		$products = array();
		if ( ! empty($dataCart))  {
			$product = $serviceLocator->get('eCommerce/Model/Product');
			$productChecks = array();
			$totalquantity = 0;
			foreach ($dataCart as $kc => $vc) {
				$totalquantity = $totalquantity + $vc['product_quantity'];	
				if (isset($productChecks[$vc['product_id']])) {
					$products[$kc] = $productChecks[$vc['product_id']];
				} else {
					$productChecks[$vc['product_id']] = $product->getProductById($vc['product_id']);
					$products[$kc] = $productChecks[$vc['product_id']];
				}			
			}			
		}
		// Lấy coupon nếu có
		$sessionCoupon = new Container('ecommerce_coupon');
		$coupons = $sessionCoupon->coupons;
		$sessionCoupon->coupons = '';
		
		// push meta
        $renderer = $this->getServiceLocator()->get('Zend\View\Renderer\PhpRenderer');
        $renderer->headTitle('Mua sắm trực tuyến - Shop VnExpress');
        $renderer->headMeta()
                ->appendName('keywords', 'Mua sắm chất lượng, an toàn với các sản phẩm chính hãng giá tốt trên shop.vnexpress.net. Nhận ưu đãi và các khuyến mãi với số lượng giới hạn dành riêng cho độc giả của VnExpress..')
                ->appendName('description', 'Điện thoại, Máy tính bảng, Máy vi tính, Laptop, Máy ảnh, Máy quay phim, Phụ kiện công nghệ, Thiết bị công nghệ, Tai nghe, Loa, USB');	
		return new ViewModel(array(            
			'dataProfile'  	=> $dataProfile,
			'cart'			=> $dataCart,
			'products'		=> $products,
			'totalquantity'	=> $totalquantity,
			'retailId'		=> $retailId,
			'coupons' 		=> $coupons,
			'action' 		=> 'order'
        ));		
    }


    public function ajaxCheckOrderPayAction($product, $dataProfile, $product_quantity) {

        $messages = array();
        $messages['check'] = true;

        $product_quantity = (int) $product_quantity;

        /**
         * datdx2 : Check flash sale
         */
        if (isset($product['flash_cond']) && is_array($product['flash_cond']) && !empty($product['flash_cond'])) {
            $current_time = time();
            foreach ($product['flash_cond'] as $flash_cond) {
                if ( (strtotime($flash_cond['begin']) < $current_time) && ($current_time < strtotime($flash_cond['end']))) {

                    if ($flash_cond['sell'] < 1) {
                        $messages['error'] = 'Rất tiếc! Trong giỏ hàng của quý khách có sản phẩm flash sale '.$product['name'].' đã hết hàng. Vui lòng xóa sản phẩm này khỏi giỏ hàng của bạn.';
                        $messages['check'] = false;
                        return $messages;
                    }

                }
            }
        }
        // End check flash sale

        /**
         * datdx2 : Check flash sale
         */
        if (isset($product['flash_cond']) && is_array($product['flash_cond']) && !empty($product['flash_cond'])) {
            $flash_sell_product_key = 'flash_sale_product_'.(int)$product['_id'];
            $flash_sell_product_redis = $this->getServiceLocator()->get('Connection\Redis')->get($flash_sell_product_key);
            $phone = trim($dataProfile['phone']);

            $current_time = time();

            foreach ($product['flash_cond'] as $flash_cond) {
                if ( (strtotime($flash_cond['begin']) < $current_time) && ($current_time < strtotime($flash_cond['end']))) {

                    if (isset($flash_cond['limit_product'])) {
                        $limit_quantity_in_session_flash = (int) $flash_cond['limit_product'];
                    } else {
                        $limit_quantity_in_session_flash = 0;
                    }

                    if ($limit_quantity_in_session_flash > 0) {
                        if (isset($flash_sell_product_redis[$phone])) {
                            $flash_log = $flash_sell_product_redis[$phone];
                            $user_flash_created = $flash_log['created'];
                            if ((strtotime($flash_cond['begin']) < $user_flash_created) && ($user_flash_created < strtotime($flash_cond['end']))) {
                                $user_buy_quantity = (int)$product_quantity + (int)$flash_log['qtty'];
                                if ($user_buy_quantity > $limit_quantity_in_session_flash) {
                                    /*$messages['error'] = 'Bạn đã mua sản phẩm này trong giờ flash sale. Sản phẩm này có giới hạn số lượng bán ra. Hãy quay trở lại vào đợt bán flash sale tiếp theo.';
                                    $messages['check'] = false;
                                    return $messages;*/
                                }
                            }
                        } else {

                            $user_buy_quantity = $product_quantity;
                            if ($user_buy_quantity > $limit_quantity_in_session_flash) {
                                /*$messages['error'] = 'Trong giỏ hàng của quý khách có sản phẩm flash sale '.$product['name'].' có giới hạn số lượng mua tối đa '.(int)$limit_quantity_in_session_flash.' sản phẩm. Vui lòng giảm số lượng hoặc xóa sản phẩm này khỏi giỏ hàng của bạn.';
                                $messages['check'] = false;
                                return $messages;*/
                            }

                        }
                    }
                }
            }
        }

        /**
         * datdx2 : Check flash sale sắp hết hàng
         */
        if (isset($product['flash_cond']) && is_array($product['flash_cond']) && !empty($product['flash_cond'])) {
            $current_time = time();
            foreach ($product['flash_cond'] as $flash_cond) {
                if ( (strtotime($flash_cond['begin']) < $current_time) && ($current_time < strtotime($flash_cond['end']))) {

                    $user_buy_quantity = $product_quantity;
                    if ($user_buy_quantity > $flash_cond['sell']) {
                        $messages['error'] = 'Rất tiếc! Trong giỏ hàng của quý khách có sản phẩm flash sale '.$product['name'].' sắp hết hàng. Vui lòng chỉ mua 1 sản phẩm.';
                        $messages['check'] = false;
                        return $messages;
                    }

                }
            }
        }
        // End check flash sale

        return $messages;
    }
	
	/**
     * Bước 3 Thanh toán
     * @author duandm     
     * @author vinhlq9 : update thanh toán theo từng retailer
     */
	public function ajaxOrderPayAction()
	{
	    if (isset($_POST['profile'])) {
            setcookie('shop_profile_cart', $_POST['profile'], time() + (86400 * 30));
        }

		$request = $this->getRequest();
        $response = $this->getResponse();
        	
        if ($request->isXmlHttpRequest() && $request->isPost()) {

        	// check giỏ hàng còn thì tiếp tục.
        	$sessionCart = new Container('ecommerce_cart');
			if(!$sessionCart->cart) {
                $messages['phone'] = 'Quý khách đã đặt hàng rồi. vui lòng kiểm tra chi tiết đơn hàng qua email.';
				$response->setStatusCode(422);
                $response->setContent(\Zend\Json\Json::encode($messages));
                return $response;
			}

			$requestData = $request->getPost();	
			// valid data
			$request = $request->getPost()->toArray();
            $valid = new \Zend\Validator\NotEmpty();
            $messages = array();
            // valid profile
            foreach ($request['profile'] as $key => $value) {
                if ( ! $valid->isValid($value)) {
                    $messages[$key] = 'Trường này không được bỏ trống.';
                }
            }
			if ( ! $valid->isValid($request['shipment'])) {
                $messages['shipment'] = 'Bạn chưa chọn phương thức giao hàng.';
            }
			// quangkh vaild fullname
			if ( $request['profile']['fullname'] && strrpos(trim($request['profile']['fullname']), ' ') == false ) {
				$messages['fullname'] = (empty($messages['fullname'])) ? 'Định dạng Họ và Tên không đúng.' : $messages['fullname'];
			}
            // valid profile email
            $valid = new \Zend\Validator\EmailAddress();
            if ( ! $valid->isValid($request['profile']['email'])) {
                $messages['email'] = (empty($messages['email'])) ? 'Định dạng email không đúng.' : $messages['email'];
            }
            // valid profile phone
            $valid = new \Zend\Validator\Digits();
            if ( ! $valid->isValid($request['profile']['phone'])) {
                $messages['phone'] = (empty($messages['phone'])) ? 'Định dạng số điện thoại không đúng.' : $messages['phone'];
            } else {
            	$profilePhone = substr($request['profile']['phone'], 0, 2);
            	$valid = new \Zend\Validator\StringLength();
            	if ($profilePhone == '01') {
            		$valid->setMax(11); $valid->setMin(11);
            		if ( ! $valid->isValid($request['profile']['phone'])) {
		                $messages['phone'] = 'Định dạng số điện thoại không đúng.';
		            }
            	} elseif ($profilePhone == '09' || $profilePhone == '08') {
            		$valid->setMax(10); $valid->setMin(10);
            		if ( ! $valid->isValid($request['profile']['phone'])) {
		                $messages['phone'] = 'Định dạng số điện thoại không đúng.';
		            }
            	} else {
            		$messages['phone'] = 'Định dạng số điện thoại không đúng.';
            	}
            }
           	if ((int) $request['receipt']['checked'] > 0) {
           		$valid = new \Zend\Validator\NotEmpty();
	            foreach ($request['receipt'] as $key => $value) {
	            	if ($key != 'checked') {
		                if ( ! $valid->isValid($value)) {
		                    $messages['receipt'] = 'Chưa nhập thông tin hợp đồng.';
		                    break;
		                }
	            	}
	            }
           	}
            unset($request['receipt']['checked']);
            $response->getHeaders()->addHeaderLine('Content-Type', 'application/json');
            if ( ! empty($messages)) {
                $response->setStatusCode(422);
                $response->setContent(\Zend\Json\Json::encode($messages));
                return $response;
            }

			$retailId = $request['retail_id'];
			$coupon = $request['coupon'];
			$receipt = $request['receipt'];
			$dataProfile = $request['profile'];
			$shipment = $request['shipment'];
			$checkpayment = (int) $request['txtcheckpayment'];		
			$dataCart = array();
			$serviceLocator = $this->getServiceLocator();		
			$modelcart = $serviceLocator->get('Cart/Model/Cart');
			$modelCoupon = $serviceLocator->get('eCommerce\Model\Coupon');
			$modleProduct = $serviceLocator->get('eCommerce\Model\Product');
			if ($checkpayment == 5) {
				// thanh toán trả góp
				$dataCart = $modelcart->getInstallmentProductToCart();	
			} else {
				$dataCart = $modelcart->getProductToCart();	
			}

			/**
			 * lay id san pham để check xem id nay có phải trong recomend không
			 * sau đó để biết có lưu tracking ng này mua không
			 */
			$config = $serviceLocator->get('Config');
			$cookie_pro_show = isset($config['_COOKIE_PRO_SHOW']) ? $config['_COOKIE_PRO_SHOW'] : '';

			$list_pro_cookie = '';
			if(isset($_COOKIE[$cookie_pro_show])) {
				$list_pro_cookie = '@'.$_COOKIE[$cookie_pro_show];
			}
			$list_pro_true = '';//Luu sp co trong cookie ng dung vao day

			if(isset($dataCart)){
				foreach($dataCart as $key=>$val_pro){
					if(isset($val_pro)){
						foreach($val_pro as $key1=>$val){
							$proId_check = $val['product_id'];
							if(substr_count($list_pro_cookie,$proId_check)>0){
								$list_pro_true[] = $proId_check;
							}
						}
					}
				}
			}
			//Xu ly Rabit
			$session = session_id();
			$dataTracking = array(
				'data_list_id' => $list_pro_true,
				'session'=>$session
			);

			if($list_pro_true) {
				$config = $serviceLocator->get('Config');
				$configExchange = $config['rabbitmq']['routing'];
				$rabbitMQ = $serviceLocator->get('Connection\RabbitMQ');
				$messages1['susscess'] = $rabbitMQ->basicPublish($configExchange['insert_tracking']['exchange'], $dataTracking, 'update_isbuy');
			}
			//End rabit

			if ((int) $retailId > 0) { 
				$dataCart = $dataCart[$retailId];
			}
			$user = $this->pluginHelper()->checkUser($redirect = false);
			if (empty($dataProfile) && empty($dataCart)) {
				return $this->redirect()->toRoute('ecommerce_payment', array('action' => 'retail', 'id' => $retailId));
			}

			$config = $this->getServiceLocator()->get('Config');			
			$modelPayment = $serviceLocator->get('eCommerce/Model/Payment');
			$reqData = array();

            $remote = new \Zend\Http\PhpEnvironment\RemoteAddress;
            $reqData['ip_address'] = trim($remote->getIpAddress());

			$reqData['address'] = $dataProfile['address'];
			// Quangkh - check neu k phai nganluong thi k update address
			if ($checkpayment != 6 || $checkpayment != 7) {
				if ( ! empty( $dataProfile['district'])) {
					$reqData['address'] = $dataProfile['address'] . ', ' . $dataProfile['district'];
				}
				if ( ! empty( $dataProfile['city'])) {
					$reqData['address'] = $reqData['address'] . ', ' . $dataProfile['city'];
				}
			}

			$reqData['content'] = mb_substr(strip_tags($request['content']),0, 300, 'UTF-8');
			$reqData['content'] = str_replace(array('!', '@', '#', '$', '%', '^', '&', '*', '(', ')', '_', '+', '=', '-', '{', '}', '|', '"', ':', '?', '.', '>', '<', ',', '/', ';', '\\', '', '\'', '~', '`'), '', $reqData['content']);
			$reqData['paymentType'] = $checkpayment; // 1: tiền mặt, 2 chuyển khoản, 3 senPay, 4 napas, 6|7 nganluong|tragop
			$reqData['userIdMyvne'] = $user['user_myvne_id'];			
			$reqData['user_id'] = $user['user_id'];
			$reqData['email'] = trim($dataProfile['email']);
			$reqData['fullname'] = trim($dataProfile['fullname']); // tên nhận hàng	
			$reqData['mobile'] = $coupon['phone'] = trim($dataProfile['phone']); // điện thoại nhận hàng			
			$reqData['orderDate'] = time(); // ngay dat hang
			$reqData['device_env'] = DEVICE_ENV;// môi trường_thiết bị
			$reqData['location_city_id'] = $coupon['location'] = $dataProfile['location_city_id']; // Id của city			
			$reqData['SERVER_ADDR'] = $_SERVER['SERVER_ADDR'];
			$reqData['fosp_aid'] = isset($_COOKIE['fosp_aid'])?$_COOKIE['fosp_aid']:'';
			$reqData['fosp_loc'] = isset($_COOKIE['fosp_loc'])?$_COOKIE['fosp_loc']:'';
			$reqData['fosp_gender'] = isset($_COOKIE['fosp_gender'])?$_COOKIE['fosp_gender']:'';

			$arr_phone_chan = ['01214999139','01698856341','01692932312','01293831911','0919988357','01677702337','01648520662','0994445565','0908234139','0908234138'];
			if(in_array($reqData['mobile'], $arr_phone_chan)) {
                $messages['phone'] = 'xin lỗi! Số điện thoại này đã bị chặn do spam đơn hàng nhiều lần.';
				$response->setStatusCode(422);
                $response->setContent(\Zend\Json\Json::encode($messages));
                return $response;
			}

			$arr_email_chan = ['thangchonhannguyen@gmail.com'];
			if(in_array($reqData['email'], $arr_email_chan)) {
                $messages['phone'] = 'xin lỗi! Email này đã bị chặn do spam đơn hàng nhiều lần.';
				$response->setStatusCode(422);
                $response->setContent(\Zend\Json\Json::encode($messages));
                return $response;
			}

			$timePay = strtotime((date('H:i d-m-Y' ,gmdate($reqData['orderDate']))).' + 1 days');
			$timePay = date('H:i d/m/Y',$timePay);										
			if ($checkpayment == 1 || $checkpayment == 2 || $checkpayment == 5) {
				$status = 1; //1: chờ xử lý khi thanh toán chuyển khoản, nhận tiền mặt; 
			} elseif ($checkpayment == 3 || $checkpayment == 4 || $checkpayment == 6 || $checkpayment == 7) {
				//quangkh  || $checkpayment == 6, 7 nganluong
				$status = 0; // 0: thanh toán qua senpay
			}
			$reqData['status'] = $status;
			$rpcClientDataPayment = array();
			$arrProductCart = array();
			if (!empty($dataCart)) {
				$arr_giadung = array(96,15,84,35,36,33,78,80);
				$total_giadung = 0;
				$arr_Tam = array();
				$total_price = 0;
				$rt_price = [];
				$coupon['quantity'] = [];
				$coupon['product'] = [];

				//lấy giá trị mua hàng
				// duyệt để tính tổng tiền mua hàng và tổng tiền gia dụng
				foreach ($dataCart as $rt => $itemcart){
					if($retailId == 'all'){
						$rt_price[$rt] = 0;
						foreach ($itemcart as $prd) {

							$coupon['product'][] = $prd['product_id'];
							$coupon['quantity'][$rt][$prd['product_id']] = array('quantity'=>$prd['product_quantity'],'type'=>$prd['product_type']);

							$product = $modleProduct->getProductByIdMongo((int)$prd['product_id']);
                            $validateFlashSale =  $this->ajaxCheckOrderPayAction($product, $dataProfile, $prd['product_quantity']);
                            if (isset($validateFlashSale['check']) && ($validateFlashSale['check'] == false)) {
                                $message = array();
                                $message['phone'] = $validateFlashSale['error'];
                                $response->setStatusCode(422);
                                $response->setContent(\Zend\Json\Json::encode($message));
                                return $response;
                            }
							$firstIdProductType = 0;
	                        if (!empty($prd['product_type'])) {
	                            $firstIdProductType = $prd['product_type'];
	                        } elseif($firstIdProductType == 0 && !empty($product['key_product'])){
	                            $firstIdProductType = current(array_keys($product['key_product']));
	                        }

	                        if(empty($product) || $product['product_count'][$firstIdProductType] == 0){
	                        	$messages['phone'] = 'Rất tiếc! Trong giỏ hàng của quý khách có sản phẩm đã hết hàng.';
								$response->setStatusCode(422);
					            $response->setContent(\Zend\Json\Json::encode($messages));
					            return $response;
	                        }

							$productQty = $prd['product_quantity'];
							$price = (int) $product['price_core'][$firstIdProductType];
							$priceSell = (int) $product['price_sell'][$firstIdProductType];
							$priceProductToTal = ($priceSell > 0) ? $productQty * $priceSell : $productQty * $price;

							$total_price += $priceProductToTal;
							$rt_price[$rt] += $priceProductToTal;
							if(in_array($product['category_id'], $arr_giadung)){
		                        $total_giadung += $priceProductToTal;
		                    }
						}
					} else{

						$coupon['product'][] = $itemcart['product_id'];
						$coupon['quantity'][$retailId][$itemcart['product_id']] = array('quantity'=>$itemcart['product_quantity'],'type'=>$itemcart['product_type']);

						$product = $modleProduct->getProductByIdMongo($itemcart['product_id']);
                        $validateFlashSale = $this->ajaxCheckOrderPayAction($product, $dataProfile, $itemcart['product_quantity']);

                        if (isset($validateFlashSale['check']) && $validateFlashSale['check'] == false) {
                            $message = array();
                            $message['phone'] = $validateFlashSale['error'];
                            $response->setStatusCode(422);
                            $response->setContent(\Zend\Json\Json::encode($message));
                            return $response;
                        }
						$firstIdProductType = 0;
                        if (!empty($itemcart['product_type'])) {
                            $firstIdProductType = $itemcart['product_type'];
                        } elseif($firstIdProductType == 0 && !empty($product['key_product'])){
                            $firstIdProductType = current(array_keys($product['key_product']));
                        }

                        if(empty($product) || $product['product_count'][$firstIdProductType] == 0){
                        	$messages['phone'] = 'Rất tiếc! Trong giỏ hàng của quý khách có sản phẩm đã hết hàng.';
							$response->setStatusCode(422);
				            $response->setContent(\Zend\Json\Json::encode($messages));
				            return $response;
                        }
                        
						$productQty = $itemcart['product_quantity'];
						$price = (int) $product['price_core'][$firstIdProductType];
                        $priceSell = (int) $product['price_sell'][$firstIdProductType];

						$priceProductToTal = ($priceSell > 0) ? $productQty * $priceSell : $productQty * $price;
						$total_price = $priceProductToTal;
						$rt_price[$retailId] = $priceProductToTal;
						if(in_array($product['category_id'], $arr_giadung)){
	                        $total_giadung += $priceProductToTal;
	                    }
					}
					
				}
				
				$arrcoupon = array();

				// check lại mã giảm giá nếu có
				if(!empty($coupon['code']) && !empty($coupon['id'])) {
					$coupon_ret = $modelCoupon->getPriceCoupon($coupon);
					// $coupon_ret = $modelCoupon->checkCoupon($coupon);
					if(empty($coupon_ret['error'])){
						$coupon_ret = current($coupon_ret);
						foreach ($rt_price as $rk => $rv) {
							if($rv >= $coupon_ret['price']){
								$arrcoupon[$rk] = $coupon_ret;
								break;
							}
						}
					}
				}

				//insert thông tin đơn hàng
				$rabbitRPCClient = $this->getServiceLocator()->get('Connection\RabbitMQRPCClient');

				$configPaymentType = $config['payment_type'];
				$quatang = 0;
				if($retailId == 'all'){ 

					// check sản phẩm còn hàng hay không với nhiều retailId vì product retailId trước còn nhưng product retailId sau bị hết thì khi bắn rpc nhiều lần qua vòng lặp lưu xuống data sẽ lỗi
					$hasprd = true;
					foreach ($dataCart as $key =>$it) {
						$str_product_cart = '';
						foreach ($it as $prd) {
							if($str_product_cart){
								$str_product_cart .=','.$prd['product_id'].':'.$prd['product_quantity'];
							}else{
								$str_product_cart .= $prd['product_id'].':'.$prd['product_quantity'];
							}
							$sl = 0;
							$product = $modleProduct->getProductById($prd['product_id']);


							if(empty($product)){
		                        $hasprd = false;
		                        break;
		                    }
		                    if (in_array($product['category']['parent']['id'], $configPaymentType['type1'])) {
		                    	$sl = $product['product_count'][$prd['product_type']];
		                    } elseif (in_array($product['category']['parent']['id'], $configPaymentType['type2'])) {
		                    	$sl = $product['product_count'][0];
		                    }

		                    if($sl <= 0){
	                    		$hasprd = false;
	                        	break;
	                    	}
						}
						$arrProductCart[$key] = $str_product_cart;
						if(!$hasprd) break;
					}

					if($hasprd){
						foreach ($dataCart as $key => $value) {
							$rpcClientData = $rabbitRPCClient->call(array(
								'message' => \Zend\Json\Json::encode(
									array('data' => $reqData, 'quatang' => $quatang, 'datacart' => $value, 'retail_id' => $key, 'coupon' => $arrcoupon[$key], 'shipment' => (isset($shipment[$key])) ? $shipment[$key] : null, 'receipt' => $receipt)					
								),
								'exchange' => $config['rabbitmq']['rpc']['payment']['insertOrderPayment']
							));
							$rpcClient_datapm = \Zend\Json\Json::decode($rpcClientData, \Zend\Json\Json::TYPE_ARRAY);
                            if (isset($rpcClient_datapm['check']) && ($rpcClient_datapm['check'] == false)) {
                                $messages = array();
                                $messages['phone'] = $rpcClient_datapm['messages'];
                                $response->setStatusCode(422);
                                $response->setContent(\Zend\Json\Json::encode($messages));
                                return $response;
                            }
							$arrProductCart[$rpcClient_datapm['orderId']] = $arrProductCart[$key];
							unset($arrProductCart[$key]);
							$rpcClientDataPayment[] = $rpcClient_datapm;
						}
					}
					
				} elseif ((int)$retailId > 0) {
					$str_product_cart = '';
					foreach ($dataCart as $prd) {
						if($str_product_cart){
							$str_product_cart .=','.$prd['product_id'].':'.$prd['product_quantity'];
						}else{
							$str_product_cart .= $prd['product_id'].':'.$prd['product_quantity'];
						}
					}

					$rpcClientData = $rabbitRPCClient->call(array(
						'message' => \Zend\Json\Json::encode(
							array('data' => $reqData, 'quatang' => $quatang, 'datacart' => $dataCart, 'retail_id' => $retailId, 'coupon' => $arrcoupon[(int)$retailId], 'shipment' => (isset($shipment[$retailId])) ? $shipment[$retailId] : null, 'receipt' => $receipt)					
						),
						'exchange' => $config['rabbitmq']['rpc']['payment']['insertOrderPayment']
					));
					$rpcClient_datapm = \Zend\Json\Json::decode($rpcClientData, \Zend\Json\Json::TYPE_ARRAY);
                    if (isset($rpcClient_datapm['check']) && ($rpcClient_datapm['check'] == false)) {
                        $messages = array();
                        $messages['phone'] = $rpcClient_datapm['messages'];
                        $response->setStatusCode(422);
                        $response->setContent(\Zend\Json\Json::encode($messages));
                        return $response;
                    }
					if(!empty($rpcClient_datapm['orderId'])){
						$arrProductCart[$rpcClient_datapm['orderId']] = $str_product_cart;
						$rpcClientDataPayment[] = $rpcClient_datapm;
					}
				}

				//// End thông tin insert đơn hàng
				// nếu insert thành công đơn hàng thì xử lý tiếp để hiển thị và thanh toán.
				if(!empty($rpcClientDataPayment)) {
					$codeOrderPayment = array();
					$strid = '';
					$totalPrice = 0;
					$totalFee = 0;
					foreach ($rpcClientDataPayment as $rpcClientData) {
						if($rpcClientData['checksoluong'] != false) {
							$codeOrderPayment[$rpcClientData['codeOrder']] = $rpcClientData['retailer'];
							$totalPrice += $rpcClientData['totalPrice'];
							$totalFee += $rpcClientData['totalFee'];
							$arr_Tam['codeOrder'][] = $rpcClientData['codeOrder'];
							if($strid){
								$strid .= '_';
							}
							$strid .= $rpcClientData['orderId'];
						}
					}
					if($total_giadung >= 5000000){
						//bắn job giá trị mua hàng
						$arr_Tam['email'] = $dataProfile['email'];
						$arr_Tam['fullname'] = $dataProfile['fullname']; // tên nhận hàng	
						$arr_Tam['mobile'] = $dataProfile['phone'];
						$arr_Tam['totalPrice'] = $total_giadung;
						$rabbitMQ = $serviceLocator->get('Connection\RabbitMQ');
						$rabbitMQ->basicPublish('beshop_transport', $arr_Tam, 'pricecart');
						$giadung = (int)$this->getServiceLocator()->get('Connection\Redis')->get('total_giadung');
	                    $this->getServiceLocator()->get('Connection\Redis')->set('total_giadung',($giadung+1));
					}

					if (!empty($codeOrderPayment) && $totalPrice > 0) {
						// quangkh them payemntType == 6 : nganluong
						if ($reqData['paymentType'] == 3 || $reqData['paymentType'] == 4 || $reqData['paymentType'] == 6 || $reqData['paymentType'] == 7) {
							$transactionInfo = (trim($reqData['content'])) ? 'Thanh toan FO' : 'SHOPVNEXPRESS_' . $strid . '_' . $totalPrice;
							if ($reqData['paymentType'] == 3) {		
								$partnerPayment = 1;
								//khai báo thông tin kết nối senPay					
								$returnUrl = $config['payment']['url_success'];	//Khai báo url nhận kết quả trả về
								//Tạo link thanh toán đến SenPay.vn
								$url = $modelPayment->buildCheckoutUrl($returnUrl, $transactionInfo,  $strid, $totalPrice);
							} elseif ($reqData['paymentType'] == 4 || $reqData['paymentType'] == 6 || $reqData['paymentType'] == 7) {	// quangkh them type = 6 thanh toan qua nganluong
								if ($reqData['paymentType'] == 4) {
									$partnerPayment = 2;
									$getMerchantTntRef = "FO_" . $strid;
									//khai báo thông tin kết nối napas
									$secretKey = $config['payment']['secretKey'];
									$returnUrl = $config['payment']['url_success'];    //Khai báo url nhận kết quả trả về
									//Tạo link thanh toán đến napas
									$modelPayment->setSecureSecret($secretKey);
									$modelPayment->setVirtualPaymentUrl($config['payment']['napas_url']);
									$arrPostData = array(
										'Title' => 'shop.vnexpress.net',
										'vpc_Version' => '2.0',
										'vpc_Command' => 'pay',
										'vpc_AccessCode' => $config['payment']['accessCode'],
										'vpc_MerchTxnRef' => $getMerchantTntRef,
										'vpc_Merchant' => $config['payment']['merchant_napas'],
										'vpc_OrderInfo' => $strid,
										'vpc_Amount' => $totalPrice * 100,
										'vpc_Locale' => 'vn',
										'vpc_Currency' => 'VND',
										'vpc_ReturnURL' => $config['payment']['url_success'], //Khai báo url nhận kết quả trả về
										'vpc_BackURL' => 'https://shop.vnexpress.net',
										'vpc_TicketNo' => $_SERVER['SERVER_ADDR']
									);
									$url = $modelPayment->redirect($arrPostData);
								}
								else {
									// quangkh - lay data thanh toan qua nganluong
									$partnerPayment = 3; // nganluong
//									var_dump($transactionInfo); die;
//									$data['cancelUrl'] = URL_DEMO;
									$data['cancelUrl'] = $config['payment_nganluong']['URL_DEMO'];
									$data['amount'] = intval(preg_replace('@\D+@', '', $totalPrice));
//							$data['orderCode'] = date('dmY') . '_' . uniqid();
									$data['orderCode'] = $strid;
									$data['currency'] = 'VND';
									$data['orderDescription'] = trim($reqData['content'])!=''?$reqData['content']:$transactionInfo;
									$data['totalItem'] = intval($productQty);
									$data['checkoutType'] = ($reqData['paymentType'] == 6) ? 1 : 2; // 0-Thanh toán thường + trả góp; 1-Thanh toán thường; 2-Thanh toán trả góp
									$data['buyerName'] = trim($dataProfile['fullname']);
									$data['buyerEmail'] = trim($dataProfile['email']);
									$data['buyerPhone'] = trim($dataProfile['phone']);
									$data['buyerAddress'] = trim($dataProfile['address']);
									$data['buyerCity'] = trim($dataProfile['city']);
									$data['buyerCountry'] = 'Việt Nam';
									$data['paymentHours'] = 48; //48 tiếng :  Thời gian cho phép thanh toán (tính bằng giờ)

//									print_r($data); die;
//									$config         = $serviceLocator->get('Config');
									// quangkh - check product có trong danh sách trả góp free qua nganluong
									if(in_array((int)$prd['product_id'], $config['product_tra_gop_0']))
										$config_key = $config['payment_nganluong_free'];
									else
										$config_key = $config['payment_nganluong'];
									$alepay = new Alepay($config_key);
									$result = $alepay->sendOrderToAlepay($data); // Khởi tạo
									if (isset($result) && !empty($result->checkoutUrl)) {
										$url = $result->checkoutUrl;
									} else
									{
										// mua hang ko thanh cong
										return $response->setContent(\Zend\Json\Json::encode(array(
											'error' => 5,
											'message' => $result->errorDescription
										)));
									}

								}

								/////////// Insert thông tin thanh toán vào bảng pay_transaction///////
								foreach (array_keys($codeOrderPayment) as $orderValue) {
									$reqDatatran = array(
										'userIdMyvne' 		=> $dataProfile['user_id'], //nếu khách có tài khoản thì lưu userIdMyvne
										'email' 			=> $dataProfile['email'],            
										'address' 			=> $dataProfile['address'].', '.$dataProfile['district'].', '.$dataProfile['city'],
										'fullname' 			=> $dataProfile['fullname'], // tên nhận hàng,
										'mobile' 			=> $dataProfile['phone'], // điện thoại nhận hàng
										'totalPrice'   		=> $totalPrice,	//tổng số tiền cần thanh toán,và đây chính là tổng số tiền chúng ta gửi sang bên cổng thanh toán
										'payment'			=> $reqData['paymentType'], // 1: tiền mặt, 2 chuyển khoản, 3 senPay, 4 napas	, 6 nganluong
										'transaction_info' 	=> $reqData['content'], //Thông tin về giao dịch
										'urlvne'			=> $url,
										'partnerPayment' 	=> $partnerPayment, // đối tác thanh toán : 1 senpay, 2: Napas, 3: nganluong
										'orderCode' 		=> $orderValue, // Mã đơn hàng
										'paymentId' 		=> '',	// Mã giao dịch senpay				
										'paymentType' 		=> '',	//  Hình thức thanh toán: 1 - Thanh toán Tạm giữ (tiền người mua đã thanh toán nhưng SenPay đang giữ hộ); 2 - Thanh toán ngay (tiền đã chuyển vào tài khoản SenPay của người bán)			
										'errorCode' 		=> '',	// Mã lỗi trả về: 0 - Thành công; !0 - Lỗi				
										'errorText'			=> '',	// Mô tả lỗi
										'secureCode' 		=> '',	// Mã kiểm tra	
										'coupon_id'			=> (int) $coupon['id'],
										'coupon_type'		=> $coupon['type'],
										'gift_code'			=> $coupon['code'],
										'shipment' => (isset($shipment[$key])) ? $shipment[$key] : null,
										'created' 			=> time(),
										'checkupdate'		=> 1 // 1 insert, 2 update
									);													
									//insert vào bảng Transaction
									$rabbitRPCClient = $this->getServiceLocator()->get('Connection\RabbitMQRPCClient');
									$rpcClientData = $rabbitRPCClient->call(array(
										'message' => \Zend\Json\Json::encode($reqDatatran),
										'exchange' => $config['rabbitmq']['rpc']['payment']['insertTransactionPayment']
									));		
									$rpcClientData = \Zend\Json\Json::decode($rpcClientData, \Zend\Json\Json::TYPE_ARRAY);				
									/////////// end Insert thông tin thanh toán vào bảng pay_transaction///////					
								}
							}
						} elseif ($reqData['paymentType'] == 1 || $reqData['paymentType'] == 2 || $reqData['paymentType'] == 5) {
							///// khi thanh toán thành công đối với CDO, chuyển khoản ///////////////
							//// Thực hiện xóa đơn hàng, update số lượng, gửi mail ///////////////////////////
							$viewModel = new ViewModel();
							$viewModel->setTemplate('e-commerce/payment/template_email.phtml');
							$viewRender = $serviceLocator->get('ViewRenderer');	
							$product = $serviceLocator->get('eCommerce/Model/Product');
							$couponModer = $serviceLocator->get('eCommerce/Model/Coupon');
							$userModel = $serviceLocator->get('User\Model\User');
							$products = array();
							$productChecks = array();
							$rpcOrderData = array();
							if ($retailId == 'all') {
								foreach ($dataCart as $key => $value) {
									foreach ($value as $kc => $vc) {	
										if (isset($productChecks[$vc['product_id']])) {
											$products[$kc] = $productChecks[$vc['product_id']];
										} else {

											$prd = $product->getProductById($vc['product_id']);
							                $productChecks[$vc['product_id']] = $prd;
											$products[$kc] = $productChecks[$vc['product_id']];
										}
										// update số lượng khi mua hàng thành công đối với COD, chuyển khoản
										if ( ! empty($vc['product_type'])) {
											$rpcOrderData[] = array('product_id' => $vc['product_id'], 'type' => $vc['product_type'], 'count' => $vc['product_quantity']);					
										} else {
											$rpcOrderData[] = array('product_id' => $vc['product_id'], 'count' => $vc['product_quantity']);					
										}
									}	
								}
							} elseif ((int) $retailId > 0) {
								foreach ($dataCart as $kc => $vc) {	
									if (isset($productChecks[$vc['product_id']])) {
										$products[$kc] = $productChecks[$vc['product_id']];
									} else {

										$prd = $product->getProductById($vc['product_id']);
										$productChecks[$vc['product_id']] = $prd;
										$products[$kc] = $productChecks[$vc['product_id']];
									}
									// update số lượng khi mua hàng thành công đối với COD, chuyển khoản
									if ( ! empty($vc['product_type'])) {
										$rpcOrderData[] = array('product_id' => $vc['product_id'], 'type' => $vc['product_type'], 'count' => $vc['product_quantity']);					
									} else {
										$rpcOrderData[] = array('product_id' => $vc['product_id'], 'count' => $vc['product_quantity']);					
									}
								}
							}	 									
							if ($reqData['paymentType'] == 1) {
								$pay = "Thanh toán tiền mặt khi nhận hàng";
							} elseif($reqData['paymentType'] == 2) {
								$pay = "Chuyển khoản qua ngân hàng";					
							} elseif($reqData['paymentType'] == 5) {
								$pay = "Mua trả góp";					
							}
							$viewModel->setVariables(array(
								'orderCode' 	=> $codeOrderPayment,
								'cart'			=> $dataCart,
								'dataProfile' 	=> $dataProfile,
								'product' 	    => $product,
								'products'		=> $products,
								'user'		    => $userModel,
								'couponModer'	=> $couponModer,
								'retailId'		=> $retailId,
								'pay'			=> $pay,
								'orderDate' 	=> $reqData['orderDate'],
								'timePay'		=> $timePay,
								'paymentType'   => $reqData['paymentType'],
								'totalPrice'    => $totalPrice,
								'totalFee'    => $totalFee,
							));		
							$rabbitMQ = $serviceLocator->get('Connection\RabbitMQ');
							$resultTemplate = $viewRender->render($viewModel);			
							$listemail 	= $serviceLocator->get('Config')['support']['listemail']; //danh sách cc email
							$listemail = array_merge(array($dataProfile['email']), $listemail);
							foreach($listemail as $itememail) {
								$pramemail = array(
									'subject' => 'Thông báo mua hàng thành công từ shop.vnexpress.net',
									'receiver' => $itememail,
									'content' => $resultTemplate					
								);				
								$rabbitMQ->basicPublish($config['rabbitmq']['routing']['mail']['exchange'], $pramemail, 'mail');	
							}																							
							//////////////////end gửi mail khi thanh toán thành công /////////////// 
							
							$rabbitRPCClient = $this->getServiceLocator()->get('Connection\RabbitMQRPCClient');					
							$rpcClientData = $rabbitRPCClient->call(array(
								'message' => \Zend\Json\Json::encode(array($rpcOrderData)),
								'exchange' => 'beshop_rpc_order'
							));
							$rpcClientData = \Zend\Json\Json::decode($rpcClientData, \Zend\Json\Json::TYPE_ARRAY);							
							// xóa giỏ hàng
							if ($retailId == 'all') {
								$rabbitMQ = $serviceLocator->get('Connection\RabbitMQ');
								foreach ($dataCart as $key => $value) {
									$clearCart = $modelcart->clearProductToCart($key);						
									if (isset($user['user_id'])) {							
										$rabbitMQ->basicPublish($config['rabbitmq']['routing']['cart']['exchange'], array('user_id' => $user['user_id'], 'cart' => $clearCart), 'sync');
									}					
								}
							} elseif ((int) $retailId > 0) {
								$clearCart = $modelcart->clearProductToCart($key);		
								$modelcart->clearInstallmentProductToCart();		
								$rabbitMQ = $serviceLocator->get('Connection\RabbitMQ');				
								if (isset($user['user_id'])) {							
									$rabbitMQ->basicPublish($config['rabbitmq']['routing']['cart']['exchange'], array('user_id' => $user['user_id'], 'cart' => $clearCart), 'sync');
								}	
							}
						}
					}

					// mua hàng thành công
					$error = 1;
				} else {
					// mua hàng không thành công
					$error = null;
				}
			}

			// trả kết quả hiển thị trang success
			$response->setStatusCode(200);	
			$response->setContent(\Zend\Json\Json::encode(array(
				'error' => $error,
				'message' => 'OK',
				'codeOrder' => ( ! empty($codeOrderPayment)) ? implode(',', array_keys($codeOrderPayment)) : null,
				'codeOrderTracking' => ( ! empty($codeOrderPayment)) ? array_keys($codeOrderPayment) : null,
				'url'		=> $url,
				'timePay'   => $timePay,
				'arrProductCart' => $arrProductCart
			)));
        } else {
        	// Dữ liệu không hợp lệ
			$response->setContent(\Zend\Json\Json::encode(array(
				'error' => 2,
				'message' => 'error'
			)));
		}
		return $response;	
	}
	
	/**
     * Nhận kết quả trả về thanh toán trực tuyến qua senPay, napas
     * @author duandm     
     */
	public function successAction()
    {			
    	$orderCode = array();
    	$totalPrice = 0;
		$fromQuery = $this->params()->fromQuery();
		$serviceLocator = $this->getServiceLocator();			
		$config = $this->getServiceLocator()->get('Config');
		$modelPayment = $serviceLocator->get('eCommerce/Model/Payment');				
        $modelcart = $serviceLocator->get('Cart/Model/Cart');
        $modelretailer = $serviceLocator->get('eCommerce/Model/Retail');
        $user = $serviceLocator->get('User\Model\User'); 
		$dataCart = $modelcart->getProductToCart();
		//quangkh
		$verifyPaymentNganluong = false;
		$obj_data = false;

		if(isset($fromQuery['transaction_info']))
        {
            $resutlPayment['transaction_info'] =  $fromQuery['transaction_info'];
        }
		if(isset($fromQuery['order_code']))
        {
            $resutlPayment['order_code'] =  $fromQuery['order_code'];             			
        }
		if(isset($fromQuery['payment_type']))
        {
            $resutlPayment['payment_type'] =  $fromQuery['payment_type'];             			
        }
		if(isset($fromQuery['payment_id']))
        {
            $resutlPayment['payment_id'] =  $fromQuery['payment_id'];             			
        }
		if(isset($fromQuery['price']))
        {
            $resutlPayment['price'] =  $fromQuery['price'];             			
        }		
		if(isset($fromQuery['error_code']))
        {
            $resutlPayment['error_code'] =  $fromQuery['error_code'];             			
        }
		if(isset($fromQuery['error_text']))
        {
            $resutlPayment['error_text'] =  $fromQuery['error_text'];             			
        }
		if(isset($fromQuery['secure_code']))
        {
            $resutlPayment['secure_code'] =  $fromQuery['secure_code'];             			
        }
		$urlsenpay = 'transaction_info='.$resutlPayment['transaction_info'].'&order_code='.$resutlPayment['order_code'].'&payment_id='.$resutlPayment['payment_id'].'&payment_type='.$resutlPayment['payment_type'].'&price='.$resutlPayment['price'].'&error_code='.$resutlPayment['error_code'].'&secure_code='.$resutlPayment['secure_code'];
		
		// xác thực url khi thanh toán thành công từ senPay
		$verifyPayment = $modelPayment->verifyPaymentUrl_Success($resutlPayment['transaction_info'],
			$resutlPayment['order_code'],$resutlPayment['price'],$resutlPayment['payment_id'],$resutlPayment['payment_type'],
			$resutlPayment['error_code'],$resutlPayment['secure_code']
		);		
		///////////// xác thực url khi thanh toán thành công từ napas ////////////
		if ($verifyPayment == false) {
			// QuangKH - thanh toan qua nganluong
			if (isset($fromQuery['data']) && isset($fromQuery['checksum'])) {
				$config         = $serviceLocator->get('Config');
				$encryptKey = $config['payment_nganluong']['encryptKey'];
				$alepay = new Alepay($config['payment_nganluong']);
				$utils = new \AlepayUtils();
				$result = $utils->decryptCallbackData($fromQuery['data'], $encryptKey);
//				$config['payment_nganluong']['callbackUrl'];
				$obj_data = json_decode($result);
				$resutlPayment = [];
				if ($obj_data->errorCode === '000' || $obj_data->errorCode === '155') {
					$verifyPaymentNganluong = true;
					$resutlPayment = json_decode($alepay->getTransactionInfo($obj_data->data), true);
				}
				$urlResponse = $_SERVER['REQUEST_URI'];
//				echo $obj_data->data;
//				echo '<br>Lấy thông tin giao dịch<br>';
//				$info = json_decode($alepay->getTransactionInfo($obj_data->data));
//				echo '<pre>';
//				print_r($obj_data);
//				echo '</pre>';
			} else {


				if (isset($fromQuery['vpc_AdditionalData'])) {
					$resutlPayment['vpc_AdditionalData'] = $fromQuery['vpc_AdditionalData'];
				}

				if (isset($fromQuery['vpc_Amount'])) {
					$resutlPayment['vpc_Amount'] = $fromQuery['vpc_Amount'];
				}

				if (isset($fromQuery['vpc_BatchNo'])) {
					$resutlPayment['vpc_BatchNo'] = $fromQuery['vpc_BatchNo'];
				}

				if (isset($fromQuery['vpc_Command'])) {
					$resutlPayment['vpc_Command'] = $fromQuery['vpc_Command'];
				}

				if (isset($fromQuery['vpc_CurrencyCode'])) {
					$resutlPayment['vpc_CurrencyCode'] = $fromQuery['vpc_CurrencyCode'];
				}

				if (isset($fromQuery['vpc_Locale'])) {
					$resutlPayment['vpc_Locale'] = $fromQuery['vpc_Locale'];
				}

				if (isset($fromQuery['vpc_MerchTxnRef'])) {
					$resutlPayment['vpc_MerchTxnRef'] = $fromQuery['vpc_MerchTxnRef'];
				}

				if (isset($fromQuery['vpc_Merchant'])) {
					$resutlPayment['vpc_Merchant'] = $fromQuery['vpc_Merchant'];
				}
				if (isset($fromQuery['vpc_OrderInfo'])) {
					$resutlPayment['vpc_OrderInfo'] = $fromQuery['vpc_OrderInfo'];
				}

				if (isset($fromQuery['vpc_ResponseCode'])) {
					$resutlPayment['vpc_ResponseCode'] = $fromQuery['vpc_ResponseCode'];
				}

				if (isset($fromQuery['vpc_TransactionNo'])) {
					$resutlPayment['vpc_TransactionNo'] = $fromQuery['vpc_TransactionNo'];
				}

				if (isset($fromQuery['vpc_Version'])) {
					$resutlPayment['vpc_Version'] = $fromQuery['vpc_Version'];
				}

				if (isset($fromQuery['vpc_SecureHash'])) {
					$resutlPayment['vpc_SecureHash'] = $fromQuery['vpc_SecureHash'];
				}

				if (isset($fromQuery['vpc_CardType'])) {
					$resutlPayment['vpc_CardType'] = $fromQuery['vpc_CardType'];
				}

				$urlResponse = 'vpc_AdditionalData= ' . $resutlPayment['vpc_AdditionalData'] . '&vpc_Amount=' . $resutlPayment['vpc_Amount'] . '&vpc_BatchNo=' . $resutlPayment['vpc_BatchNo'] . '&vpc_Command=' . $resutlPayment['vpc_Command'] . '&vpc_CurrencyCode=' . $resutlPayment['vpc_CurrencyCode'] . '&vpc_Locale=' . $resutlPayment['vpc_Locale'] . '&vpc_MerchTxnRef=' . $resutlPayment['vpc_MerchTxnRef'] . '&vpc_Merchant=' . $resutlPayment['vpc_Merchant'] . '&vpc_OrderInfo=' . $resutlPayment['vpc_OrderInfo'] . '&vpc_ResponseCode=' . $resutlPayment['vpc_ResponseCode'] . '&vpc_TransactionNo=' . $resutlPayment['vpc_TransactionNo'] . '&vpc_Version=2.0&vpc_SecureHash=' . $resutlPayment['vpc_SecureHash'];
				$modelPayment->setSecureSecret($config['payment']['secretKey']);
				$modelPayment->checkSum($resutlPayment);
				$verifyPaymentNapas = $modelPayment->isValidSecureHash();
			}
		}
		// quangkh - them payment nganluong
		if ($verifyPayment == true || ($verifyPaymentNapas == true && $resutlPayment['vpc_ResponseCode'] == 0)|| ($verifyPaymentNganluong == true && $obj_data)) {
			//update lại thông tin giao dịch từ senpay
			if ($verifyPayment == true) {
				$pay = "Thanh toán trực tuyến qua thẻ ATM/ Visa/ Master";
				$reqData = array(	
					'user_id'			=> $dataProfile['userIdMyvne'],
					'email'				=> $dataProfile['email'],
					'address'			=> $dataProfile['address'].', '.$dataProfile['district'].', '.$dataProfile['city'],
					'fullname'			=> $dataProfile['fullname'],
					'mobile'			=> $dataProfile['mobile'],
					'orderCode' 		=> $resutlPayment['order_code'], // Mã đơn hàng				
					'paymentId' 		=> $resutlPayment['payment_id'],	// Mã giao dịch senpay				
					'paymentType' 		=> $resutlPayment['payment_type'],	//  Hình thức thanh toán: 1 - Thanh toán Tạm giữ (tiền người mua đã thanh toán nhưng SenPay đang giữ hộ); 2 - Thanh toán ngay (tiền đã chuyển vào tài khoản SenPay của người bán)			
					'errorCode' 		=> $resutlPayment['error_code'],	// Mã lỗi trả về: 0 - Thành công; !0 - Lỗi				
					'errorText'			=> $resutlPayment['error_text'],	// Mô tả lỗi
					'secureCode' 		=> $resutlPayment['secure_code'],	// Mã kiểm tra								
					'urlsenpay' 		=> $config['payment']['url_success'].'?'.$urlsenpay, // url senpay trả về
					'created' 			=> time(),
					'SERVER_ADDR'		=> $_SERVER['SERVER_ADDR'],
					'checkupdate'		=> 2, // 1 insert, 2 update,
					'verifyPayment'		=> $verifyPayment,
					'verifyPaymentNapas' => $verifyPaymentNapas
				);
			}
			if ($verifyPaymentNapas == true)	{			
				$pay = "Thanh toán trực tuyến bằng thẻ ATM nội địa/Visa/Master/Amex/JCB";
				$totalPrice = $resutlPayment['vpc_Amount'];
				$arrOrderId = explode('_', $resutlPayment['vpc_OrderInfo']);
				if($arrOrderId){
					foreach ($arrOrderId as $value_orderid) {
						$order = $user->getOrderByOrderId($value_orderid);
				        if($order){
							$orderCode[] = $order['orderCode'];
				        }
					}
				}
				if ( ! empty($orderCode)) {
					$rabbitRPCClient = $this->getServiceLocator()->get('Connection\RabbitMQRPCClient');		
					foreach ($orderCode as $od) {
						$reqData = array(	
							'orderCode' 			=> $od, // Mã đơn hàng				
							'vpc_OrderInfo' 		=> $resutlPayment['vpc_OrderInfo'], // Mã đơn hàng				
							'vpc_AdditionalData' 	=> $resutlPayment['vpc_AdditionalData'],
							'vpc_BatchNo' 			=> $resutlPayment['vpc_BatchNo'],
							'vpc_MerchTxnRef' 		=> $resutlPayment['vpc_MerchTxnRef'],
							'vpc_Merchant' 			=> $resutlPayment['vpc_Merchant'],								
							'vpc_TransactionNo' 	=> $resutlPayment['vpc_TransactionNo'],					
							'vpc_SecureHash'		=> $resutlPayment['vpc_SecureHash'],
							'vpc_CardType'			=> $resutlPayment['vpc_CardType'],					
							'vpc_ResponseCode' 		=> $resutlPayment['vpc_ResponseCode'],					
							'urlResponse' 		=> $config['payment']['url_success'].'?'.$urlResponse, // url napas trả về
							'created' 			=> time(),
							'SERVER_ADDR'		=> $_SERVER['SERVER_ADDR'],
							'checkupdate'		=> 2, // 1 insert, 2 update,
							'verifyPayment'		=> $verifyPayment,
							'verifyPaymentNapas' => $verifyPaymentNapas
						);
						//Log Transaction
						$rpcClientData = $rabbitRPCClient->call(array(
							'message' => \Zend\Json\Json::encode($reqData),
							'exchange' => $config['rabbitmq']['rpc']['payment']['insertTransactionPayment']
						));	
						$rpcClientData = \Zend\Json\Json::decode($rpcClientData, \Zend\Json\Json::TYPE_ARRAY);
					}	
				}
			}

			// --------------------- QuangKH - luu payment nganluong -----------------------
			if ($verifyPaymentNganluong == true) {
				if ($obj_data->errorCode === '000') {
					$pay = "Thanh toán trực tuyến - Alepay.vn";
				} elseif ($obj_data->errorCode === '155') {
					$pay = "Thanh toán trả góp - Alepay.vn";
				}

				$totalPrice = $resutlPayment['amount'];
				$arrOrderId = explode('_', $resutlPayment['orderCode']);
//				var_dump($arrOrderId); die;

				if($arrOrderId){
					foreach ($arrOrderId as $value_orderid) {
						$order = $user->getOrderByOrderId($value_orderid);
						if($order){
							$orderCode[] = $order['orderCode'];
						}
					}
				}

				if(!empty($orderCode)) {
					$rabbitRPCClient = $this->getServiceLocator()->get('Connection\RabbitMQRPCClient');
					foreach ($orderCode as $od) {
						$reqData = array(
							'orderCode' 			=> $od, // Mã đơn hàng
							'transactionCode' 	=> $resutlPayment['transactionCode'],
							'currency' 	=> $resutlPayment['currency'],
							'buyerEmail' 			=> $resutlPayment['buyerEmail'],
							'buyerPhone' 		=> $resutlPayment['buyerPhone'],
							'cardNumber' 			=> $resutlPayment['cardNumber'],
							'buyerName'		=> $resutlPayment['buyerName'],
							'status'			=> $resutlPayment['status'],
							'message' 		=> $resutlPayment['message'],
							'bankCode' 		=> $resutlPayment['bankCode'],
							'bankName' 		=> $resutlPayment['bankName'],
							'bankHotline' 		=> $resutlPayment['bankHotline'],
//							'method' 		=> $resutlPayment['method'],
							'cardType' 		=> $resutlPayment['method'], // quy chuẩn chung
							'transactionTime' 		=> $resutlPayment['transactionTime'],
							'successTime' 		=> $resutlPayment['successTime'],
							'merchantFee' 		=> $resutlPayment['merchantFee'],
							'payerFee' 		=> $resutlPayment['payerFee'],
							'urlResponse' 		=> $urlResponse, // url napas trả về
							'created' 			=> time(),
							'SERVER_ADDR'		=> $_SERVER['SERVER_ADDR'],
							'checkupdate'		=> 2, // 1 insert, 2 update,
							'verifyPayment'		=> $verifyPayment,
							'verifyPaymentNganluong' => $verifyPaymentNganluong
						);
						//Log Transaction
						$rpcClientData = $rabbitRPCClient->call(array(
							'message' => \Zend\Json\Json::encode($reqData),
							'exchange' => $config['rabbitmq']['rpc']['payment']['insertTransactionPayment']
						));
						$rpcClientData = \Zend\Json\Json::decode($rpcClientData, \Zend\Json\Json::TYPE_ARRAY);
					}
				}

			}
			// quangkh - gửi mail trên môi trường live
			if (APPLICATION_ENV == 'production') {

				///////////////gửi mail khi thanh toán thành công //////////////
				$viewModel = new ViewModel();
				$viewModel->setTemplate('e-commerce/payment/template_email.phtml');
				$viewRender = $serviceLocator->get('ViewRenderer');
				$couponModer = $serviceLocator->get('eCommerce/Model/Coupon');

				if (!empty($orderCode)) {
					$dataCartTmp = array();
					$orderTmp = array();
					foreach ($orderCode as $od) {
						$order = $user->getOrderDetailByOrderCode(array(
							'orderCode' => $od,
						));
						if ($order['retailer_id']) {
							$retailer = $modelretailer->getRetailerById($order['retailer_id']);
							$orderTmp[$od] = $retailer['name'];
						}
						if (!empty($dataCart[$order['retailer_id']])) {
							$dataCartTmp = array_merge($dataCartTmp, $dataCart[$order['retailer_id']]);
						}
					}
					$dataCart = $dataCartTmp;
				}

				if (!empty($dataCart)) {
					$product = $serviceLocator->get('eCommerce/Model/Product');
					$products = array();
					$productChecks = array();
					foreach ($dataCart as $kc => $vc) {
						if (isset($productChecks[$vc['product_id']])) {
							$products[$kc] = $productChecks[$vc['product_id']];
						} else {
							$prd = $product->getProductById($vc['product_id']);
							$productChecks[$vc['product_id']] = $prd;
							$products[$kc] = $productChecks[$vc['product_id']];
						}
					}
				}
				$product = $serviceLocator->get('eCommerce/Model/Product');
				$userModel = $serviceLocator->get('User\Model\User');
				$viewModel->setVariables(array(
					'orderCode' => $orderTmp,
					'cart' => $dataCart,
					'couponModer' => $couponModer,
					'dataProfile' => $dataProfile,
					'products' => $products,
					'pay' => $pay,
					'user' => $userModel,
					'product' => $product,
					'orderDate' => $rpcClientData['created'],
					'paymentType' => 3,
					'totalPrice' => $totalPrice
				));
				$resultTemplate = $viewRender->render($viewModel);
				$rabbitMQ = $serviceLocator->get('Connection\RabbitMQ');
				$listemail = $serviceLocator->get('Config')['support']['listemail']; //danh sách cc email
				$listemail = array_merge(array($dataProfile['email']), $listemail);
				foreach ($listemail as $itememail) {
					$pramemail = array(
						'subject' => 'Thông báo mua hàng thành công từ shop.vnexpress.net',
						'receiver' => $itememail,
						'content' => $resultTemplate
					);
					$rabbitMQ->basicPublish($config['rabbitmq']['routing']['mail']['exchange'], $pramemail, 'mail');
				}
				///////////////end gửi mail khi thanh toán thành công //////////////

				// gửi email code quà tặng coffe house
				if(!empty($orderCode)){
					$sendGift = false;
			        $mongoDB = $serviceLocator->get('Connection\MongoDB');
			        $MongoOD = $mongoDB->selectCollection('ProductOrder');
			        $MongoCP = $mongoDB->selectCollection('coupons');
			        $user_gift = [];
			        $coupon_gift = [];
			        $user_gift['code'] = null;
			        
			        foreach ($orderCode as $v) {
			            $orderGift = $MongoOD->findOne(['orderCode' => $v, 'status' => 2], ['fullname', 'email']);
			            if(!empty($orderGift)){
			            	$orderGift['email'] = trim($orderGift['email']);
			            	if($orderGift['email'] == 'anhdtp@fpt.com.vn'){
			            		break;
			            	}
			                $sendGift = true;
			                $user_gift['name'] = $orderGift['fullname'];
			                $user_gift['email'] = $orderGift['email'];
			                $time = strtotime(date('d-m-Y'));
			                // coffehouse
			                $coupon_gift = $MongoCP->findOne(['type' => 'coffehouse', 'status' => 2, 'active' => $time], ['code']);
			                if(!empty($coupon_gift)){
			                    $user_gift['code'] = $coupon_gift['code'];
			                    $coupon_gift['email'] = $orderGift['email'];
			                }
			                break;
			            }
			        }
			 
			        if(!empty($sendGift) && !empty($user_gift['code'])){
			            $viewRender = $serviceLocator->get('ViewRenderer');
			            $viewModel = new ViewModel();
			            $viewModel->setTemplate('e-commerce/payment/email_gift.phtml');
			            $viewModel->setVariables(array(
			                'user_gift' => $user_gift,
			            ));

			            $resultTemplate = $viewRender->render($viewModel);
			            $pramemail = array(
			                'subject' => '[SHOPVNEXPRESS] - GỬI CODE QUÀ TẶNG',
			                'receiver' => $user_gift['email'],
			                'content' => $resultTemplate
			            );

			            //send email thông báo 
			            $rabbitMQ->basicPublish($config['rabbitmq']['routing']['mail']['exchange'], $pramemail, 'mail');

			            // cập nhật lại trạng thái sử dụng gift
	                    $rabbitMQ = $serviceLocator->get('Connection\RabbitMQ');
	                    $rabbitMQ->basicPublish('ecommerce_frontend_gift_happy_thursday',$coupon_gift,'update');
			            
			        }
			    }
			}
			//update số lượng sản phẩm khi mua hàng thành công khi thanh toan qua senpay
			$rpcOrderData = array();
			foreach($dataCart as $itempro) {
				if ( ! empty($itempro['product_type'])) {
					$rpcOrderData[] = array('product_id' => $itempro['product_id'], 'type' => $itempro['product_type'], 'count' => $itempro['product_quantity']);					
				} else {
					$rpcOrderData[] = array('product_id' => $itempro['product_id'], 'count' => $itempro['product_quantity']);					
				}
			}

			if ( ! empty($rpcOrderData)) {
				$rabbitRPCClient = $this->getServiceLocator()->get('Connection\RabbitMQRPCClient');				
				$rpcClientData = $rabbitRPCClient->call(array(
					'message' => \Zend\Json\Json::encode(array($data)),
					'exchange' => 'beshop_rpc_order'
				));
				$rpcClientData = \Zend\Json\Json::decode($rpcClientData, \Zend\Json\Json::TYPE_ARRAY);								
			}
			return $this->redirect()->toUrl('/payment/successcdo?code=' . implode(',', $orderCode));
		} else {
			//log giao dịch không thành công
			//update lại thông tin giao dịch từ senpay	
			//Log Transaction
			$rabbitRPCClient = $this->getServiceLocator()->get('Connection\RabbitMQRPCClient');
			if ( ! empty($orderCode)) {
				foreach ($orderCode as $od) {
					$reqData = array(	
						'orderCode' 		=> $od, // Mã đơn hàng				
						'paymentId' 		=> $resutlPayment['payment_id'],	// Mã giao dịch senpay				
						'paymentType' 		=> $resutlPayment['payment_type'],	//  Hình thức thanh toán: 1 - Thanh toán Tạm giữ (tiền người mua đã thanh toán nhưng SenPay đang giữ hộ); 2 - Thanh toán ngay (tiền đã chuyển vào tài khoản SenPay của người bán)			
						'errorCode' 		=> $resutlPayment['error_code'],	// Mã lỗi trả về: 0 - Thành công; !0 - Lỗi				
						'errorText'			=> $resutlPayment['error_text'],	// Mô tả lỗi
						'secureCode' 		=> $resutlPayment['secure_code'],	// Mã kiểm tra				
						'urlResponse' 		=> 'https://shop.vnexpress.net'.$_SERVER['REQUEST_URI'], // url trả về
						'created' 			=> time(),
						'SERVER_ADDR'		=> $_SERVER['SERVER_ADDR'],
						'logerror'			=> 1,
						'checkupdate'		=> 2 // 1 insert, 2 update
					);													
					$rpcClientData = $rabbitRPCClient->call(array(
						'message' => \Zend\Json\Json::encode($reqData),
						'exchange' => $config['rabbitmq']['rpc']['payment']['insertTransactionPayment']
					));		
					$rpcClientData = \Zend\Json\Json::decode($rpcClientData, \Zend\Json\Json::TYPE_ARRAY);				
				}
			}		
			return $this->redirect()->toUrl('/payment/successerror');
		}				
    }
	/**
     * thanh toán thành công qua CDO, chuyển khoản
     * @author duandm     
     */
	public function successcdoAction()
    {			
		$fromQuery = $this->params()->fromQuery();
		$orderCode = '';
		if (isset($fromQuery['code'])) {
            $orderCode =  $fromQuery['code'];
            $orderCode = explode(',', $orderCode);
        }
		if (isset($fromQuery['type'])) {
            $type =  $fromQuery['type'];
        }
        if ( ! empty($orderCode)) {
			$serviceLocator = $this->getServiceLocator();
			$user = $serviceLocator->get('User\Model\User');  
			// $retaiterModel = $serviceLocator->get('eCommerce\Model\Retail');
			// $arrRetailer = $retaiterModel->getRetailers();
			$orders = array();   
			foreach ($orderCode as $value) {
			   	 $orders[] = $user->getOrderDetailByOrderCode(array(
		            'orderCode' => $value,            
		        ));
		   	}   

		   	$order = array();
		   	$order['detail'] = array();
		   	$order['total_price'] = 0;
		   	$order['total_price_fee'] = 0;
		   	$order['retailer'] = array();
		   	$order['coupon'] = array();
			if (!empty($orders)) {
				$retailer = $serviceLocator->get('eCommerce\Model\Retail');
				$orderCode = '';

				foreach ($orders as $od) {
					// check trạng thái thanh toán napas thất bại
					if(empty($od['status'])){
						$modelPayment = $serviceLocator->get('eCommerce\Model\Payment');
						$modelPayment->setSecureSecret("7B8FEDCCD14026BC56D39DA41C22083A");
						$modelPayment->setVirtualPaymentUrl("https://payment.napas.com.vn/gateway/vpcdps");
						$payment_dr = [
							'vpc_Version' => '2.2',
							'vpc_Merchant' => 'TRUCTUYENFPT',
							'vpc_AccessCode' => 'T1R2UCT3U5YE4NF6PT',
							'vpc_Command' => 'queryDR',
							'vpc_User' => 'vnequery',
							'vpc_Password' => 'ecom123',
							'vpc_MerchTxnRef' => 'FO_'.$od['_id']
						];

						$ret_status = $modelPayment->getQueryResult($payment_dr);
						if(!empty($ret_status)){
							$rabbitMQ = $this->getServiceLocator()->get('Connection\RabbitMQ');
        					$rabbitMQ->basicPublish('ecommerce_frontend_update_order_napas',['_id' => $od['_id']], 'update');
						}
					}
					$retail = $retailer->getDetailRetail((int)$od['retailer_id']);
					if((int)$od['coupon_id'] > 0 && (int)$od['coupon_price'] > 0){
						$order['coupon'] = array(
							'id' => $od['coupon_id'],
							'type' => $od['coupon_type'],
							'price' => $od['coupon_price'],
						);
					}
					$paymentType = $od['paymentType'];
					$order['detail'] = array_merge($order['detail'], $od['detail']);
					$order['total_price'] += $od['totalPrice'];
					$order['total_price_fee'] += isset($od['shipment']['ServiceFee']) ? (int) $od['shipment']['ServiceFee'] : 0;
					$order['retailers'][] = $od['retailer_id'];
					$order['order_date'] = $od['orderDate'];
					$orderCode[$od['orderCode']] = $retail['name'];
					$order['orderId'] = $od['orderId'];
				}
			}

			if($orders['paymentType']) {
				$paymentType = $orders['paymentType'];
				// quangkh
				// 1: tiền mặt COD, 2 chuyển khoản, 3 senPay, 4 napas, 6|7 nganluong
			}
			$product = $serviceLocator->get('eCommerce/Model/Product');
			if ( ! empty($order['detail'])) {			
				$products = array();
				$productChecks = array();
				$totalQuantity = 0;			
				foreach($order['detail'] as $id => $item) {
					$datacart[$id] = array(
						'product_quantity' => $item['quantity'],
						'product_id' => $item['productId'],
					);
					if (isset($item['productType'])) {
						$datacart[$id]['product_type'] = $item['productType'];
					} elseif (isset($item['productLocation'])) {
						$datacart[$id]['product_location'] = $item['productLocation'];
					}
				}					
				foreach ($datacart as $kc => $vc) {
					$totalQuantity = $totalQuantity + $vc['product_quantity'];
					if (isset($productChecks[$vc['product_id']])) {
						$products[$kc] = $productChecks[$vc['product_id']];
					} else {
						$prd = $product->getProductById($vc['product_id']);
		                $productChecks[$vc['product_id']] = $prd;
						$products[$kc] = $productChecks[$vc['product_id']];
					}
				}			
			}
			if ($order['order_date']) {
				$timePay = strtotime((date('H:i d-m-Y' , gmdate($order['order_date']))) . ' + 1 days');
				$timePay = date('H:i d/m/Y', $timePay);	
			}
			//xóa giỏ hàng
			$modelcart = $serviceLocator->get('Cart/Model/Cart');
			$user = $this->pluginHelper()->checkUser($redirect = false);							
			foreach ($order['retailers'] as $retailerId) {
				$clearCart = $modelcart->clearProductToCart($retailerId);
				if (isset($user['user_id'])) {	
					$config = $serviceLocator->get('Config');										
					$rabbitMQ = $serviceLocator->get('Connection\RabbitMQ');
					$rabbitMQ->basicPublish($config['rabbitmq']['routing']['cart']['exchange'], array('user_id' => $user['user_id'], 'cart' => $clearCart), 'sync');
				}	
			}	
			foreach ($orders as $kd => $od) {
				foreach($od['detail'] as $ot => $dt) {
					$prd = $product->getProductById($dt['productId']);
					$od['detail'][$ot]['name'] = $prd['name'];
					// $od['detail'][$ot]['sku'] = $prd['attributes']['sku']['value'];
					$od['detail'][$ot]['category'] = $prd['category']['parent']['name'];
					$od['detail'][$ot]['category_id'] = $prd['category']['parent']['id'];
					$orders[$kd] = $od;
				}
			}	
			
			$this->layout()->setVariables(array(
	            'step' => 3,
				'products' => $products,
				// 'arrRetailer' => $arrRetailer,
				'cart'			=> $datacart,
				'action' => 'convert'
	        ));
			// push meta
	        $renderer = $this->getServiceLocator()->get('Zend\View\Renderer\PhpRenderer');
			$renderer->headTitle('Mua sắm trực tuyến - Shop VnExpress');
	        $renderer->headMeta()
	                ->appendName('keywords', 'Mua sắm chất lượng, an toàn với các sản phẩm chính hãng giá tốt trên shop.vnexpress.net. Nhận ưu đãi và các khuyến mãi với số lượng giới hạn dành riêng cho độc giả của VnExpress..')
	                ->appendName('description', 'Điện thoại, Máy tính bảng, Máy vi tính, Laptop, Máy ảnh, Máy quay phim, Phụ kiện công nghệ, Thiết bị công nghệ, Tai nghe, Loa, USB');
			return new ViewModel(array(   
				'orders' 		=> $orders,       
				'type'			=> $paymentType,
				'cart'			=> $datacart,
				'products'		=> $products,
				'orderCode'		=> $orderCode,
				'orderId'		=> $order['orderId'],
				'timePay'		=> $timePay,
				'totalquantity'	=> $totalQuantity,
				'retailId' 		=> $orders['retailer_id'],
				'coupon'		=> $order['coupon'],
				'totalPriceOrder' => $order['total_price'],
				'totalPriceFee' => $order['total_price_fee'],
				'action' => 'successfull'
	        ));		
        }
    }	
	/**
     * Thanh toán thất bại
     * @author duandm     
     */
	public function successerrorAction()
    {			
		return new ViewModel(array(            
			
        ));		
    }
	/**
     * Lấy thông tin quận huyện theo id tỉnh thành
     * @author duandm
     * @return json
     */
    public function cityAction()
    {
        $request = $this->getRequest();
        $response = $this->getResponse();
        // Kiểm tra có phải là một request ajax
        if ($request->isXmlHttpRequest()) {
            $params = $this->params()->fromQuery();
            $locationCityId = (int) $params['location_city_id'];
            if ($locationCityId > 0) {
                $serviceLocator = $this->getServiceLocator();
                $locationModel = $serviceLocator->get('eCommerce\Model\Location');
				$params =array('parent' => $locationCityId);
                $locationListsDistrict = $locationModel->getLocationListsByCity($params);
                $response->setStatusCode(200);
                $response->setContent(\Zend\Json\Json::encode(array(
                    'locationDistrict' => $locationListsDistrict,
                )));
                return $response;
            }
        }
        $response->setStatusCode(422);
        $response->setContent(\Zend\Json\Json::encode(array(
            'error' => true,
            'message' => 'Thao tác không hợp lệ',
        )));
        return $response;
    }	

    public function couponAction()
    {
    	$request = $this->getRequest();
        $response = $this->getResponse();
    	if ($request->isXmlHttpRequest() && $request->isPost() && !empty($request->getPost('code'))) {
 
    		$serviceLocator = $this->getServiceLocator();
    		$rabbitRPCClient = $serviceLocator->get('Connection\RabbitMQRPCClient');
    		$config = $serviceLocator->get('Config');
    		
			$dataCart = array();
			$modelcart = $serviceLocator->get('Cart\Model\Cart');
			$dataCart = $modelcart->getProductToCart();
			$quantity = [];
			foreach ($dataCart as $rt => $it) {
				foreach ($it as $prd) {
					$quantity[$rt][$prd['product_id']] = array('quantity'=>$prd['product_quantity'],'type'=>$prd['product_type']);
				}
			}

            $remote = new \Zend\Http\PhpEnvironment\RemoteAddress;
            $ip =  $remote->getIpAddress();

            $params = [
            	'code' => trim($request->getPost('code')),
            	'product' => $request->getPost('product'),
            	'location' => (int)$request->getPost('location'),
            	'phone' => trim($request->getPost('phone')),
            	'email' => trim($request->getPost('email')),
            	'total_price' => $request->getPost('total_price'),
            	'quantity' => $quantity,
            	'aid' => $_COOKIE['fosp_aid'],
                'ip_address' => $ip
            ];

            $rpcClientData = $rabbitRPCClient->call(array(
                'message' => \Zend\Json\Json::encode($params),
                'exchange' => $config['rabbitmq']['rpc']['coupon']['exchange']['coupon']
            ));
            $rpcClientData = \Zend\Json\Json::decode($rpcClientData, \Zend\Json\Json::TYPE_ARRAY);
            // $modelCoupon = $serviceLocator->get('eCommerce\Model\Coupon');
            // $rpcClientData = $modelCoupon->getPriceCoupon($params);

            $response->setContent(\Zend\Json\Json::encode(array(
				'coupons' => $rpcClientData
			)));
			$response->getHeaders()->addHeaderLine('Content-Type', 'application/json');
			return $response;
		}
    }

    public function installmentAction()
    {
    	return $this->redirect()->toRoute('ecommerce'); // trả góp
    	$params = $this->params()->fromQuery();
    	$productId = $this->params('id');
    	$retailId = 1; // FTG
    	$dataProfile = array();
    	if ((int) $productId > 0) {
    		$request = $this->getRequest();
    		$serviceLocator = $this->getServiceLocator();
    		$cart = $serviceLocator->get('Cart/Model/Cart');
    		$cart = $cart->getInstallmentProductToCart();
    		if (empty($cart) || $productId != $cart[$retailId][$productId]['product_id']) {
				return $this->redirect()->toRoute('ecommerce');
			} else {
				$cart = $cart[$retailId];
				$product = $serviceLocator->get('eCommerce/Model/Product');
				$products[$productId] = $product->getProductById($productId);
				// nếu đăng nhập myvne lấy profiles từ myvne
				$sessionUser = $this->pluginHelper()->checkUser($redirect = false);
				$user = $serviceLocator->get('User\Model\User');
				if ($sessionUser['user_id']) {									
					$dataProfile = $user->getUserById($sessionUser['user_id']);		
				}
				$location = $serviceLocator->get('eCommerce\Model\Location');
				// get location 
				$locations['city'] = $location->getLocationListsByCity(array('parent' => 0));		
				ksort($locations['city']);
				$locationFirstCity = current($locations['city']);
				if ($dataProfile['location_city_id']) {
					$cityId = $dataProfile['location_city_id'];	
				} else {
					$cityId = $locationFirstCity['_id'];	
				}
				$locations['district'] = $location->getLocationListsByCity(array('parent' => $cityId));
				ksort($locations['district']);	
				// push meta
		        $renderer = $this->getServiceLocator()->get('Zend\View\Renderer\PhpRenderer');
		        $renderer->headTitle('Mua sắm trực tuyến - Shop VnExpress');
		        $renderer->headMeta()
		                ->appendName('keywords', 'Mua sắm chất lượng, an toàn với các sản phẩm chính hãng giá tốt trên shop.vnexpress.net. Nhận ưu đãi và các khuyến mãi với số lượng giới hạn dành riêng cho độc giả của VnExpress..')
		                ->appendName('description', 'Điện thoại, Máy tính bảng, Máy vi tính, Laptop, Máy ảnh, Máy quay phim, Phụ kiện công nghệ, Thiết bị công nghệ, Tai nghe, Loa, USB');		

		        $this->layout()->setVariables(array(
		            'step' => 2
		        ));
				return new ViewModel(array(
		            'locations' 	=> $locations,
					'dataProfile'  	=> $dataProfile,
					'cart'			=> $cart,
					'products'		=> $products,
					'retailId' 		=> $retailId,
					'action' 		=> 'retail',
		        ));
			}
    	} else {
    		return $this->redirect()->toRoute('ecommerce');
    	}
    }

    public function shipmentAction()
    {
        $response = $this->getResponse();

        $data = '{"data":{"36":{"_id":"36","name":"Alobuy","manager":2,"partner":0,"delivery_area":[1,32,57,66,75,91,107,116,128,139,148,156,165,175,187,198,209,219,229,243,259,268,279,291,304,322,334,341,354,367,375,387,398,408,424,434,443,456,468,478,489,511,520,528,542,552,561,580,595,610,621,633,646,656,665,675,703,713,725,734,742,751,761]},"558":{"_id":"558","name":"Phan L\u00ea","manager":1,"partner":1,"delivery_area":null,"total_price":479000,"items":[{"Weight":400,"FromDistrictCode":"0217","FromDistrictName":"Qu\u1eadn Ph\u00fa Nhu\u1eadn","ToDistrictCode":"1A01","ToDistrictName":"Qu\u1eadn Ba \u0110\u00ecnh","ServiceID":53321,"ServiceName":"2-3 Ng\u00e0y","ServiceFee":35200,"Length":10,"Width":10,"Height":19,"totalFree":35200,"source":0}]}}}';

        $response->setContent($data);
        $response->getHeaders()->addHeaderLine('Content-Type', 'application/json');
        return $response;
        // ship nội thành
//
		//$localNoiThanh_HCM = [1575,1578,1581,1582,1583,1584,1586,1587,1588,1589,1590,1591,1592,1594,1595];
		//$localNoiThanh_HaNoi = [1542,1545,1549,1552,1554,1555,1565,1569];
        //$localNoiThanh_HCM_HaNoi = [1575,1578,1581,1582,1583,1584,1586,1587,1588,1589,1590,1591,1592,1594,1595,1542,1545,1549,1552,1554,1555,1565,1569];
		//$localNoiThanh_DN = [1607,1608,1611,1612,1613,1614];
		

        $localNoiThanh_HCM = [42,43,44,46,47,48,49,50,51,52,54,55,41,35,38];
   	    $localNoiThanh_HaNoi = [2,14,9,29,5,15,12,25];
        $localNoiThanh_DN = array(67, 71, 72, 73, 74, 68);
//    	$localNoiThanh_HCM_HaNoi = [42,43,44,46,47,48,49,50,51,52,54,55,41,35,38,2,14,9,29,5,15,12,25];
		$localNoiThanh_HCM_HaNoi = array_merge($localNoiThanh_HCM,$localNoiThanh_HaNoi);
		$localNoiThanh_HCM_HaNoi_DN = array_merge($localNoiThanh_HCM_HaNoi,$localNoiThanh_DN);
    	$request = $this->getRequest();
        $response = $this->getResponse();
        $data = array();
    	if ($request->isXmlHttpRequest() && $request->isPost() && ! empty($request->getPost('location_district_id')) && ! empty($request->getPost('retailers'))) {
    		$districtId = $request->getPost('location_district_id');
    		$province = $request->getPost('province');
    		$district = $request->getPost('district');
    		$address = $request->getPost('address');
    		$serviceLocator = $this->getServiceLocator();
    		$retailer = $serviceLocator->get('eCommerce\Model\Retail');
    		// $arrRetail = $retailer->getRetailers();
    		$arrFreeship = $retailer->getFreeship();

    		$retailerIds = explode(',', $request->getPost('retailers'));
    		$config = $serviceLocator->get('Config');
    		$retailers = array();
    		$clientParams = array(
	            'ApiSecretKey' => $config['api_ghn']['api_secret_key'],
		        'ApiKey' => $config['api_ghn']['api_key'],
		        'ClientID' => $config['api_ghn']['client_id'],
		        'Password' => $config['api_ghn']['password']
		    );
    		if ( ! empty($retailerIds)) {
    			$cart = $serviceLocator->get('Cart\Model\Cart');
    			$cart = $cart->getProductToCart();
    			$product = $serviceLocator->get('eCommerce\Model\Product');
    			$clientServiceList = new \Zend\Http\Client($config['api_ghn']['api_get_service_list'], array(
		            'adapter' => '\Zend\Http\Client\Adapter\Curl',
		            'curloptions' => $config['api_ghn']['api_curloptions']
		        ));
		        $clientServiceList->setMethod('POST');
		        $clientCalculateFee = new \Zend\Http\Client($config['api_ghn']['api_calculate_service_fee'], array(
		            'adapter' => '\Zend\Http\Client\Adapter\Curl',
		            'curloptions' => $config['api_ghn']['api_curloptions']
		        ));
		        $clientCalculateFee->setMethod('POST');
    			foreach ($retailerIds as $retailerId) {
    				$retail = $retailer->getDetailRetail((int)$retailerId);
    				// if($retailerId == 392){
    				// 	$data[$retailerId] = [
    				// 		'name' => $retail['name'],
    				// 		'freeship' => 'Mã khuyến mãi sẽ được gửi qua email của quý khách.'
    				// 	];
    				// 	continue;
    				// }
    				
    				$data[$retailerId] = array(
    					'_id' => $retailerId,
    					'name' => $retail['name'],
    					'manager' => $retail['manager'],
    					'partner' => $retail['partner'],
    					'delivery_area' => $retail['delivery_area']
    				);
    				$priceProduct = 0;
					$priceProductTotal = 0;
					$weight = 0;
					$length = 0;
					$width = 0;
					$height = 0;
					$free = 0;
					$count_free = 0;
    				if (isset($retail['manager']) && (int) $retail['manager'] == 1 && (int) $retail['partner'] > 0) {
	    				$clientServiceList->setParameterPost(array_merge($clientParams, array('FromDistrictCode' => $retail['warehouse_address']['ghn_district_code'], 'ToDistrictCode' => $districtId)));
	    				$client = $clientServiceList->send();
	    				if ($client->isSuccess()) {
				        	$body = \Zend\Json\Json::decode($client->getBody(), \Zend\Json\Json::TYPE_ARRAY);
				        	$products = $cart[$retailerId];
				        	if ( ! empty($body['Services']) && ! empty($products)) {
				        		$items = array();
				        		$configCategoryId = $config['category_id'];
								$configPaymentType = $config['payment_type'];
				        		foreach ($products as $key => $prd) {
				        			$prd = $product->getProductById($prd['product_id']);
				        			$price = 0;
									$productQty = 1;
									if (in_array($prd['category']['parent']['id'], $configPaymentType['type1'])) {
										$firstIdProductType = 0;
										// Xử lý dữ liệu sản phẩm từ catagory công nghệ, gia đình
										if (isset($products[$key]['product_type'])) {
											$firstIdProductType = $products[$key]['product_type'];
										} elseif (isset($prd['product_type'])) {
											$firstIdProductType = current(array_keys($prd['product_type']));
										}
										$productQty = (isset($products[$key]['product_quantity'])) ? $products[$key]['product_quantity'] : 0;
										$price = (int) $prd['price_core'][$firstIdProductType];
								        $priceSell = (int) $prd['price_sell'][$firstIdProductType];
								        // Check gias khuyến mại theo thời gian
									    if (isset($prd['saleoff'])) {
						                    $fromDate =  $prd['saleoff']['fromtodate'][$firstIdProductType]['fromdate'];
						                    $toDate =  $prd['saleoff']['fromtodate'][$firstIdProductType]['todate'];
						                    $priceSaleOff =  $prd['saleoff']['price'][$firstIdProductType];
						                    if (time() >= $fromDate && time() <= $toDate) {
						                        $priceSell = $priceSaleOff;
						                    }
						                }
									} elseif (in_array($prd['category']['parent']['id'], $configPaymentType['type2'])) {
										// Xử lý dữ liệu từ cate giao dục
										$price = (int) $prd['price_core'][0];
								        $priceSell = (int) $prd['price_sell'][0];
								        $productQty = (isset($products[$key]['product_quantity'])) ? $cart[$retailId][$key]['product_quantity'] : 0;
									}
									$priceProduct = ($priceSell > 0) ? $productQty * $priceSell : $productQty * $price;
									$priceProductTotal += $priceProduct;

									if (isset($arrProductFree)) {
                                        if($arrProductFree[$prd['_id']]){
                                            if(in_array((int)$province,$arrProductFree[$prd['_id']]) || in_array(-1,$arrProductFree[$prd['_id']])){
                                                $free = 1;
                                            }
                                        }
                                    }

                                    if ( in_array($prd['_id'], array(40400, 40398))) {
                                        $free = 1;
                                    }

                                    // Get category free ship from config
									if (is_array($config['cate_freeship']) && !empty($config['cate_freeship'])) {
                                        if (in_array($prd['category']['parent']['id'], $config['cate_freeship'])) {
                                            $free = 1;
                                        }
                                    }

									if(!$free || sizeof($products) == 1){
										$weight += (!empty($prd['weight'])) ? (int) $prd['weight'] * $productQty : 10;
										$p_length = (!empty($prd['length'])) ? (int) $prd['length'] : 10;
										if($length<$p_length){
											$length = $p_length;
										}
										$p_width = (!empty($prd['width'])) ? (int) $prd['width'] : 10;
										if($width < $p_width){
											$width = $p_width;
										}
										$p_height = (!empty($prd['height'])) ? (int) $prd['height'] : 10;
										if($height < $p_height){
											$height = $p_height;
										}
									}
									if($free){
										$count_free ++;
									}
									
				        		}
				        		if($weight<=500 && $length<=15 && $width<=15 && $height<=10){
				        			$length = 1;
				        			$width = 1;
				        			$height = 1;
				        		}
				        		
				        		//event
				        		$source = 0;
			    				if($arrFreeship){
						            foreach ($arrFreeship as $free_event) {
						                if($free_event['fromdate'] < time() && $free_event['todate']>time()){
						                    switch ($free_event['data'][(int)$retailerId]['location']) {
						                    	case 1:
						                    		//toàn quốc
						                    		if($priceProductTotal >= $free_event['data'][(int)$retailerId]['totalprice']){
							                    		$source = $free_event['data'][(int)$retailerId]['source'];
							                    		$free = 1;
							                    	}
						                    		break;
						                    	case 2:
						                    		//khu vực HN
						                    		if((int)$province == 1 && $priceProductTotal >= $free_event['data'][(int)$retailerId]['totalprice']){
						                    			$source = $free_event['data'][(int)$retailerId]['source'];
						                    			$free = 1;
						                    		}
						                    		break;
						                    	case 3:
						                    		//khu vực HCM
						                    		if((int)$province == 32 && $priceProductTotal >= $free_event['data'][(int)$retailerId]['totalprice']){
						                    			$source = $free_event['data'][(int)$retailerId]['source'];
						                    			$free = 1;
						                    		}
						                    		break;
						                    	case 4:
						                    		//khu vực HN,HCM
						                    		if(((int)$province == 1 || (int)$province == 32) && $priceProductTotal >= $free_event['data'][(int)$retailerId]['totalprice']){
						                    			$source = $free_event['data'][(int)$retailerId]['source'];
						                    			$free = 1;
						                    		}
						                    		break;
						                    	case 5:
						                    		//nội thành HN
						                    		if(in_array((int)$district,$localNoiThanh_HaNoi) && $priceProductTotal >= $free_event['data'][(int)$retailerId]['totalprice']){
						                    			$source = $free_event['data'][(int)$retailerId]['source'];
						                    			$free = 1;
						                    		}
						                    		break;
						                    	case 6:
						                    		//nội thành HCM
						                    		if(in_array((int)$district,$localNoiThanh_HCM) && $priceProductTotal >= $free_event['data'][(int)$retailerId]['totalprice']){
						                    			$source = $free_event['data'][(int)$retailerId]['source'];
						                    			$free = 1;
						                    		}
						                    		break;
						                    	case 7:
						                    		//nội thành HN, HCM
						                    		if(in_array((int)$district,$localNoiThanh_HCM_HaNoi) && $priceProductTotal >= $free_event['data'][(int)$retailerId]['totalprice']){
						                    			$source = $free_event['data'][(int)$retailerId]['source'];
						                    			$free = 1;
						                    		}
						                    		break;
						                    	case 8:
						                    		//nội thành HN, HCM, đà nẵng
						                    		if((in_array((int)$district,$localNoiThanh_HCM_HaNoi) || in_array((int)$district,array(67,68,71,72,73,74))) && $priceProductTotal >= $free_event['data'][(int)$retailerId]['totalprice']){
						                    			$source = $free_event['data'][(int)$retailerId]['source'];
						                    			$free = 1;
						                    		}
						                    		break;
						                    	default:
						                    		# code...
						                    		break;
						                    }
						                }
						            }
						        }
						        if(!$source){
							        if($retail['freeship']['location']){
							        	switch ($retail['freeship']['location']) {
					                    	case 1:
					                    		//toàn quốc
					                    		if($priceProductTotal >= $retail['freeship']['totalprice']){
						                    		$source = 2;
						                    		$free = 1;
						                    	}
					                    		break;
					                    	case 2:
					                    		//khu vực HN
					                    		if((int)$province == 1 && $priceProductTotal >= $retail['freeship']['totalprice']){
					                    			$source = 2;
					                    			$free = 1;
					                    		}
					                    		break;
					                    	case 3:
					                    		//khu vực HCM
					                    		if((int)$province == 32 && $priceProductTotal >= $retail['freeship']['totalprice']){
					                    			$source = 2;
					                    			$free = 1;
					                    		}
					                    		break;
					                    	case 4:
					                    		//khu vực HN,HCM
					                    		if(((int)$province == 1 || (int)$province == 32) && $priceProductTotal >= $retail['freeship']['totalprice']){
					                    			$source = 2;
					                    			$free = 1;
					                    		}
					                    		break;
					                    	case 5:
					                    		//nội thành HN
					                    		if(in_array((int)$district,$localNoiThanh_HaNoi) && $priceProductTotal >= $retail['freeship']['totalprice']){
					                    			$source = 2;
					                    			$free = 1;
					                    		}
					                    		break;
					                    	case 6:
					                    		//nội thành HCM
					                    		if(in_array((int)$district,$localNoiThanh_HCM) && $priceProductTotal >= $retail['freeship']['totalprice']){
					                    			$source = 2;
					                    			$free = 1;
					                    		}
					                    		break;
					                    	case 7:
					                    		//nội thành HN, HCM
					                    		if(in_array((int)$district,$localNoiThanh_HCM_HaNoi) && $priceProductTotal >= $retail['freeship']['totalprice']){
					                    			$source = 2;
					                    			$free = 1;
					                    		}
					                    		break;
					                    	case 8:
					                    		//nội thành HN, HCM, đà nẵng
					                    		if((in_array((int)$district,$localNoiThanh_HCM_HaNoi_DN)) && $priceProductTotal >= $retail['freeship']['totalprice']){
					                    			$source = 2;
					                    			$free = 1;
					                    		}
					                    		break;
					                    	default:
					                    		# code...
					                    		break;
					                    }
							        }
							    }
				        		if($source){
				        			$count_free = sizeof($products);
				        		}
				        		//end event
								foreach ($body['Services'] as $service) {

									if($service['ShippingServiceID'] == 100036 || $service['ShippingServiceID'] == 53319){
										continue;
									}
									
									$items[] = array(
										'Weight' => $weight,
										'Length' => $length,
										'Width' => $width,
										'Height' => $height,
										'FromDistrictCode' => $retail['warehouse_address']['ghn_district_code'],
										'ToDistrictCode' => $districtId,
										'ServiceID' => $service['ShippingServiceID']
									);
								}

				        		$data[$retailerId]['total_price'] = $priceProductTotal;
				        		if ( ! empty($items)) {
				        			$clientCalculateFee->setParameterPost(array_merge($clientParams, array('Items' => $items)));
				        			$client = $clientCalculateFee->send();
				        			if ($client->isSuccess()) {
				        				$body = \Zend\Json\Json::decode($client->getBody(), \Zend\Json\Json::TYPE_ARRAY);
				        				if ( ! empty($body['Items'])) {
				        					$items = array();
											//Huynq Neu mà free ship thi lay vc cuoi
											if($free==1){
												$body_end = $body['Items'][count($body['Items'])-1];
												$body_end['totalFree'] = $body_end['ServiceFee'];
												$body_end['ServiceFee'] = 0;
												$body_end['source'] = $source;
												//$ServiceName = explode(' ', $item['ServiceName']);
												//$body_end['ServiceName'] = $ServiceName[0] . '-' . ((int)$ServiceName[0] + 1) . ' ' . $ServiceName[1];
												$items[] = $body_end;
											}else {
												foreach ($body['Items'] as $item) {
													if ((int)$item['ServiceFee'] > 0) {
														$item['ServiceFee'] = ($priceProductTotal >= 1000000) ? ceil($item['ServiceFee'] + (0.1 * $priceProductTotal * 0.007) + ($priceProductTotal * 0.007)) : $item['ServiceFee']; // bảo hiểm 0.7%
														$item['totalFree'] = $item['ServiceFee'];
														$item['source'] = $source;
														$ServiceName = explode(' ', $item['ServiceName']);
														$item['ServiceName'] = $ServiceName[0] . '-' . ((int)$ServiceName[0] + 1) . ' ' . $ServiceName[1];
														$items[] = $item;
													}
												}
											}
				       //  					if(sizeof($products) == $count_free && $free){
											// 	$items[count($items)-1]['ServiceFee'] = 0;
											// 	$free = 1;
											// }

				        					$data[$retailerId]['items'] = $items;
				        				}
				        			}
				        		}
				        	} 
		        		}

    				}else{
    					//seller tự vận chuyển
    					$products = $cart[$retailerId];
    					$configPaymentType = $config['payment_type'];
    					foreach ($products as $key => $prd) {
		        			$prd = $product->getProductById($prd['product_id']);
		        			$price = 0;
							$productQty = 1;
							if (in_array($prd['category']['parent']['id'], $configPaymentType['type1'])) {
								$firstIdProductType = 0;
								// Xử lý dữ liệu sản phẩm từ catagory công nghệ, gia đình
								if (isset($products[$key]['product_type'])) {
									$firstIdProductType = $products[$key]['product_type'];
								} elseif (isset($prd['product_type'])) {
									$firstIdProductType = current(array_keys($prd['product_type']));
								}
								$productQty = (isset($products[$key]['product_quantity'])) ? $products[$key]['product_quantity'] : 0;
								$price = (int) $prd['price_core'][$firstIdProductType];
						        $priceSell = (int) $prd['price_sell'][$firstIdProductType];
						        // Check gias khuyến mại theo thời gian
							    if (isset($prd['saleoff'])) {
				                    $fromDate =  $prd['saleoff']['fromtodate'][$firstIdProductType]['fromdate'];
				                    $toDate =  $prd['saleoff']['fromtodate'][$firstIdProductType]['todate'];
				                    $priceSaleOff =  $prd['saleoff']['price'][$firstIdProductType];
				                    if (time() >= $fromDate && time() <= $toDate) {
				                        $priceSell = $priceSaleOff;
				                    }
				                }
							} elseif (in_array($prd['category']['parent']['id'], $configPaymentType['type2'])) {
								// Xử lý dữ liệu từ cate giao dục
								$price = (int) $prd['price_core'][0];
						        $priceSell = (int) $prd['price_sell'][0];
						        $productQty = (isset($products[$key]['product_quantity'])) ? $cart[$retailId][$key]['product_quantity'] : 0;
							}
							$priceProduct = ($priceSell > 0) ? $productQty * $priceSell : $productQty * $price;
							$priceProductTotal += $priceProduct;
						}
						if($arrFreeship){
				            foreach ($arrFreeship as $free_event) {
				                if($free_event['fromdate'] < time() && $free_event['todate']>time()){
				                    switch ($free_event['data'][(int)$retailerId]['location']) {
				                    	case 1:
				                    		//toàn quốc
				                    		if($priceProductTotal >= $free_event['data'][(int)$retailerId]['totalprice']){
					                    		$free = 1;
					                    	}
				                    		break;
				                    	case 2:
				                    		//khu vực HN
				                    		if((int)$province == 1 && $priceProductTotal >= $free_event['data'][(int)$retailerId]['totalprice']){
				                    			$free = 1;
				                    		}
				                    		break;
				                    	case 3:
				                    		//khu vực HCM
				                    		if((int)$province == 32 && $priceProductTotal >= $free_event['data'][(int)$retailerId]['totalprice']){
				                    			$free = 1;
				                    		}
				                    		break;
				                    	case 4:
				                    		//khu vực HN,HCM
				                    		if(((int)$province == 1 || (int)$province == 32) && $priceProductTotal >= $free_event['data'][(int)$retailerId]['totalprice']){
				                    			$free = 1;
				                    		}
				                    		break;
				                    	case 5:
				                    		//nội thành HN
				                    		if(in_array((int)$district,$localNoiThanh_HaNoi) && $priceProductTotal >= $free_event['data'][(int)$retailerId]['totalprice']){
				                    			$free = 1;
				                    		}
				                    		break;
				                    	case 6:
				                    		//nội thành HCM
				                    		if(in_array((int)$district,$localNoiThanh_HCM) && $priceProductTotal >= $free_event['data'][(int)$retailerId]['totalprice']){
				                    			$free = 1;
				                    		}
				                    		break;
				                    	case 7:
				                    		//nội thành HN, HCM
				                    		if(in_array((int)$district,$localNoiThanh_HCM_HaNoi) && $priceProductTotal >= $free_event['data'][(int)$retailerId]['totalprice']){
				                    			$free = 1;
				                    		}
				                    		break;
				                    	case 8:
				                    		//nội thành HN, HCM, đà nẵng
				                    		if((in_array((int)$district,$localNoiThanh_HCM_HaNoi) || in_array((int)$district,array(67,68,71,72,73,74))) && $priceProductTotal >= $free_event['data'][(int)$retailerId]['totalprice']){
				                    			$free = 1;
				                    		}
				                    		break;
				                    	default:
				                    		# code...
				                    		break;
				                    }
				                }
				            }
				        }
				        if(!$source){
					        if($retail['freeship']['location']){
					        	switch ($retail['freeship']['location']) {
			                    	case 1:
			                    		//toàn quốc
			                    		if($priceProductTotal >= $retail['freeship']['totalprice']){
				                    		$free = 1;
				                    	}
			                    		break;
			                    	case 2:
			                    		//khu vực HN
			                    		if((int)$province == 1 && $priceProductTotal >= $retail['freeship']['totalprice']){
			                    			$free = 1;
			                    		}
			                    		break;
			                    	case 3:
			                    		//khu vực HCM
			                    		if((int)$province == 32 && $priceProductTotal >= $retail['freeship']['totalprice']){
			                    			$free = 1;
			                    		}
			                    		break;
			                    	case 4:
			                    		//khu vực HN,HCM
			                    		if(((int)$province == 1 || (int)$province == 32) && $priceProductTotal >= $retail['freeship']['totalprice']){
			                    			$free = 1;
			                    		}
			                    		break;
			                    	case 5:
			                    		//nội thành HN
			                    		if(in_array((int)$district,$localNoiThanh_HaNoi) && $priceProductTotal >= $retail['freeship']['totalprice']){
			                    			$free = 1;
			                    		}
			                    		break;
			                    	case 6:
			                    		//nội thành HCM
			                    		if(in_array((int)$district,$localNoiThanh_HCM) && $priceProductTotal >= $retail['freeship']['totalprice']){
			                    			$free = 1;
			                    		}
			                    		break;
			                    	case 7:
			                    		//nội thành HN, HCM
			                    		if(in_array((int)$district,$localNoiThanh_HCM_HaNoi) && $priceProductTotal >= $retail['freeship']['totalprice']){
			                    			$free = 1;
			                    		}
			                    		break;
			                    	case 8:
			                    		//nội thành HN, HCM, đà nẵng
			                    		if((in_array((int)$district,$localNoiThanh_HCM_HaNoi) || in_array((int)$district,array(67,68,71,72,73,74))) && $priceProductTotal >= $retail['freeship']['totalprice']){
			                    			$free = 1;
			                    		}
			                    		break;
			                    	default:
			                    		# code...
			                    		break;
			                    }
					        }
					    }
						//end 500k
						if($free){
							$data[$retailerId]['freeship'] = 'Nhà cung cấp miễn phí vận chuyển';
						}
    				}
    			}
    		}
    	}
    	$response->setContent(\Zend\Json\Json::encode(array(
			'data' => $data
		)));
		$response->getHeaders()->addHeaderLine('Content-Type', 'application/json');
		return $response;
    }

	public function changeLayout(MvcEvent $event)
    {
        $event->getViewModel()->setVariables(array(
            'tracking' => ''
        ));
		if (DEVICE_ENV == 1)			
			$this->layout('layout/m_payment'); 
		else
			$this->layout('layout/payment'); 			
       
    }
    
    protected function attachDefaultListeners()
    {
        parent::attachDefaultListeners();
        $events = $this->getEventManager();
        $events->attach(MvcEvent::EVENT_DISPATCH, array($this, 'changeLayout'), -1);
    }
	
    public function errorAction()
    {
        return new ViewModel();
    }
}
