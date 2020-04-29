Disclaimer - these are just notes to self, not to be trusted probably.

A comb filter is just a delay with feedback, but 100% wet, 0% dry. It has a frequency response that looks like a comb. Here's an example based on the comb filter in freeverb. This example has a basic low pass filter in its feedback to dampen it, but a comb filter doesn't necessarily need that.

```

// this is the delay
vector<float> buff;

// the read/write head of the delay
int pos = 0;

// this is the filter 'memory' 
// for the simple low pass filter 
// in the feedback loop.
float filtered = 0.f;

// this is how strong the filter is (from 0.0 to 1.0)
float damping = 0.5f;

float process(float input) {
	
	output = buff[pos];
	
	// simple low pass filter
	filtered = output * (1.f - damping) + filtered * damping;
	
	// do the feedback
	buff[pos] = input + (filtered * feedback);
	
	pos++;
	pos %= buff.size();
	return output;
}

```

An allpass filter has feed-forward too (i.e. wet signal) but feed forward and feedback coefficients are of opposite sign - so if feedback is positive, then feedforward would be negative. (can be the other way round). It has a flat frequency response, but non-flat phase response (unless the feedback and forward coeffs have different magnitudes as below, I *think*). Code, based on freeverb again. (note coeffs are different - feedforward is -1 and feedback is 0.5, so maybe the frequency response isn't flat).

```

// delay line
vector<float> buff;

// read/write head
int pos = 0;

// feedback from 0 to 1 again
float feedback = 0.5f;

float process(float input) {
	float output;
	float bufout;
	
	bufout = buffer[pos];
	
	// feedforward is negated
	output = -input + bufout;
	
	buffer[pos] = input + (bufout*feedback);

	pos++;
	pos %= buff.size();

	return output;
}

```

Interesting link:

https://www.uaudio.com/blog/allpass-filters/


This page has a block diagram of Keith Barr's reverb architecture that seems to be entirely made of allpasses and delays: http://blog.reverberate.ca/post/faust-reverb/

This page is also interesting with regards to Keith Barr's reverb: https://valhalladsp.com/2010/08/25/rip-keith-barr/

Mentions that modulating the allpasses makes it more interesting. Could modulate with a sine wave that is changing frequency all the time like simplex noise, to make it less cyclical.