192.168.36.73:8080/Glomes/fb/recieveMessage?messageid=123&messageText=merhaba&senderId=123&recipientId=12234




@RequestMapping(value = "/fb/recieveMessage" , method = RequestMethod.GET)
	public @ResponseBody String getMessages( @RequestParam(value = "messageid") String messageId, 
			@RequestParam(value = "messageText") String messageText,
			@RequestParam(value = "senderId") String senderId,
			@RequestParam(value = "recipientId") String recipientId) {
		
		
		System.out.println("message id = " + messageId);
		System.out.println("message text = " + messageText);
		System.out.println("message sender id = " + senderId);
		System.out.println("message recipientId = " + recipientId);
		
		return "1";
	}