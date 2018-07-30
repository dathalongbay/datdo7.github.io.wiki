`public function shipmentAction()
    {
        $response = $this->getResponse();

        $data = '{"data":{"36":{"_id":"36","name":"Alobuy","manager":2,"partner":0,"delivery_area":[1,32,57,66,75,91,107,116,128,139,148,156,165,175,187,198,209,219,229,243,259,268,279,291,304,322,334,341,354,367,375,387,398,408,424,434,443,456,468,478,489,511,520,528,542,552,561,580,595,610,621,633,646,656,665,675,703,713,725,734,742,751,761]},"558":{"_id":"558","name":"Phan L\u00ea","manager":1,"partner":1,"delivery_area":null,"total_price":479000,"items":[{"Weight":400,"FromDistrictCode":"0217","FromDistrictName":"Qu\u1eadn Ph\u00fa Nhu\u1eadn","ToDistrictCode":"1A01","ToDistrictName":"Qu\u1eadn Ba \u0110\u00ecnh","ServiceID":53321,"ServiceName":"2-3 Ng\u00e0y","ServiceFee":35200,"Length":10,"Width":10,"Height":19,"totalFree":35200,"source":0}]}}}';

        $response->setContent($data);
        $response->getHeaders()->addHeaderLine('Content-Type', 'application/json');
        return $response;`