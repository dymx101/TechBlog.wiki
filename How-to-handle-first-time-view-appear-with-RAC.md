> RACSignal *isFirstTimeDidAppearSignal = [[self rac_signalForSelector:@selector(viewDidAppear:)] take:1];
>     [isFirstTimeDidAppearSignal subscribeNext:^(id x) {
>         [[NSNotificationCenter defaultCenter] postNotificationName:AGCBookingFormInitializationNotification object:nil];
>     }];