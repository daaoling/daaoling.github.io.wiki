#Dynamic Binding

objecive-c is different when dispatch and call method, it use dynamic bindding (i.e send method to obj runime)

cause all object pointers (e.g. NSString *) are treated like id at runtime. 
which means in runtime, they will look up the right code (i.e right method) to execute

Is it safe?
	
	Because we mostly use static typing (e.g. NSString *) and
	the compiler is really smart to check obj will responed to method. so it's ok

So What we could do intentionally use this dangerous thing?

1. Introspection
2. Protocol

## Introspection

isKindOfClass: returns whether an object is that kind of class (inheritance included) 
isMemberOfClass: returns whether an object is that kind of class (no inheritance) 
respondsToSelector: returns whether an object responds to a given method

Class testing methods take a Class

	if ([obj isKindOfClass:[NSStringDeclaring a @protocol class]]) {
	￼￼￼    NSString *s = [(NSString *)obj stringByAppendingString:@”xyzzy”];
	}

Method testing methods take a selector (SEL)

	Special @selector() directive turns the name of a method into a selector 

	if ([obj respondsToSelector:@selector(shoot)]) {
	    [obj shoot];
	} else if ([obj respondsToSelector:@selector(shootAt:)]) {
	    [obj shootAt:target];
	}//notice the method name shootAt:

## Protocol

	@protocol Foo
		- (void)someMethod;
		- (void)methodWithArgument:(BOOL)argument;
		@property (readonly) int readonlyProperty; // getter (only) is part of this protocol
		@property NSString *readwriteProperty; // getter and setter are both in the protocol - (int)methodThatReturnsSomething;
	@end


	#import “Foo.h” // importing the header file that declares the Foo @protocol 

	@interface MyClass : NSObject <Foo> // MyClass is saying it implements the Foo @protocol
	￼￼￼(do not have to declare Foo’s methods again here, it’s implicit that you implement it)
	@end

	@implementation MyClass
		// in either case, you had better implement Foo’s @required methods here! 
	@end

	id <Foo> obj = [[MyClass alloc] init]; // compiler will love this (due to previous slides) 
	id <Foo> obj = [NSArray array]; // compiler will not like this one bit!


	@property (nonatomic, weak) id <UISomeObjectDelegate> delegate;


