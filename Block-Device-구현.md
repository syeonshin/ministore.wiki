## SimpleFakeDevice 구현
SimpleFakeDevice는 BlockDevice [trait](https://rinthel.github.io/rust-lang-book-ko/ch10-02-traits.html)을 이용하여 구현한다.

BlockDevice trait에 정의 되어 있는 fn에 대한 implementation을 모두 삭제하고, 자신의 구현으로 주어진 unit test를 모두 pass하면 과제를 완료!

simple_fake_device.rs의 line 50 ~ 123에 있는 구현을 모두 삭제

Q. 언제 usize를 쓰고 언제 u64를 쓰나? 
Q. read 함수의 result가 Vec<DataBlock> 이 아니라 Vec<&DataBlock> 이였더라면?